# ADR-0003 · 超限分两类，别给固定开销超限「压缩即可」的信号

- 状态：已采纳（2026-10-26 起分叉收口）
- 来源簇：[context-compaction](../clusters/context-compaction.md)
- 收口：`cbed9f8` → `3530970`（相隔 13m01s 的回退定案，PR #368）
- 关联题：q07 q18 q20 q21

## 背景与约束

网关面对两类完全不同的超限：一类是可丢弃的历史太长，客户端压缩一下就能继续；另一类是固定开销（系统提示词 + 工具定义 + 当前轮工具交换）本身就把预算吃满，压历史完全无效。

两者共用一个信号时，客户端会陷入「压缩 → 仍超限 → 再压缩」的空转。

## 决策

超限必须先分类再选信号，固定开销超限时禁止给出任何「压缩即可」的暗示。

## 落点

全仓非测试代码里产出 `prompt is too long` 的只有 2 处，刻意分路：

| 路径 | 处理 | 位置 |
| :--- | :--- | :--- |
| agent | `too_large` 强制降为 HTTP 400 + `invalid_request_error`，注释写明原因：Claude Code 会把每一个 413 换成通用的 32 MB 附件错误，真实字节预算被掩盖 | `agent_recovery.go:449-462` |
| word | 二选一：可压缩走 `errWordHistoryCompactable`（含 `prompt is too long` 与压缩指引），固定部分超限走 `errM365PromptTooLarge`（**不含**该字样） | `m365.go:95` / `:93` |

word 侧错误码映射在 `word.go:1119-1126` → `word_history_too_large` / `word_request_too_large`，两者都 `reject(400, …)` 且不触达上游。

裁到下限仍超时才合成文案，且合成条件明确挂在 `agent_size.go:895-897` 的「各 Stage 已裁到下限」之上。

## 被否决的替代方案

| 方案 | 代价 | 为什么否决 |
| :--- | :--- | :--- |
| 伪造 token 数字骗客户端压缩 | 数字不可信 | `cbed9f8` 落地后 13m01s 内被 `3530970` 回退，改成纯字节文案 + 工具轮感知的收缩 |
| 调大那个 32 MB 预算 | 掩盖真因 | 预算是客户端行为，不是本系统的容量 |
| 把收缩判定并入 `normalizeSummary` | 职责混淆 | 收缩回答「能不能塞下」，摘要回答「压完还能不能用」 |
| 两条传输共用一套文案 | 诱导无效压缩 | 见决策句 |

## 防线

当轮实跑 `go test ./internal/proxy -run '...TestWordCompactableHistoryOverflow...|TestWordFixedPartOverflow...' -count=1 -v` → 20 PASS / 0 FAIL / exit 0（`ok 1.726s`）。

四条分类断言：`word_history_recovery_test.go:71`（可压缩返回含 prompt-too-long）、`:102`（固定部分超限不含该字样）、`:138`（M365 链路文案保持不变）、`:149`（提交前拒绝可计数且埋点不含正文与令牌）。

## 失效边界

1. 同簇内两套做法不一致：word 侧因伪造数字被回退，但 agent 侧 `agent_recovery.go:455` 的 `LimitBytes/4` 换算至今保留，非 ASCII 场景偏差从未量化。
2. `wordHistoryShrinkable`（`m365.go:97-133`）只回答「丢掉可丢部分后是否塞得下」，不预估摘要质量，客户端压完仍可能二次超限。
3. 「用 400 而非 413」绑 Claude Code 的具体行为，换客户端必须重测。
4. 1M 至今是声明真身而非实测真身，依据只有一次 15 轮实测（909,640 tokens 可 100% 背出原文，1,026,600 时触发滑动淘汰），仓内文档自己注明「不是精确上限保证」。

## 可迁移模式

任何有滑动窗口或长度预算的链路同构：推理网关、RAG 拼装、SQL 长度上限、消息体上限。

本簇最可复用的一张纸是口径表：**窗口 ≠ 阈值 ≠ 预算 ≠ HTTP body 上限**，四个数各自独立，混用即误判。具体数值（170000 / 120000 / 80000 / 1 MiB）全部绑上游实现，零可迁移。
