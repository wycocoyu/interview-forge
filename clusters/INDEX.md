# 归簇索引（六个真实故障簇）

六簇正文已全部落地（2026-12-24，共 1,804 行），每簇带 commit SHA、日期、PR/Issue 号、文件并集与跨度天数，并附当轮实跑的测试证据。数字均带 [A]-[F] 取数口径标注。

三轮独立核证与三轮返工修正的结果：第一轮（subagent-boundary + gateway-502-retry）约 160 项断言 → 成立 143 / 不符 10 / 无法核验 7；第二轮（context-compaction + session-resume-race + quota-ledger 加 12 题抽查）约 245 项 → 成立 235 / 不符 8 / 无法核验 2；第三轮（identity-scrubbing，第二轮未进清单故补派，作者此前已自核 21 笔 SHA、SHA→PR、HEAD 行号与 41 个 PASS）约 150 项 → 成立 138 / 不符 8 / 无法核验 3；累计 26 条不符（10 + 8 + 8）已拆口径处理完：**25 条事实项已全部修正**，
第三轮余下 1 条（identity-scrubbing §9 三线落地状态）属**编排口径**，已在文内另行标注；
六份簇文件均已过独立核证。
行数与文件数均为 `wc -l` / `find` 实测（六份簇文件相加，不含本 INDEX）。

| 簇 | 主线问题 | 语料锚点 | 可迁移到 |
| :--- | :--- | :--- | :--- |
| [`gateway-502-retry`](gateway-502-retry.md) · 274 行 | 上游 502 穿透时，客户端退避与埋点怎么设计才不会自我放大 | #663 #664 #665 #616 #619 #123 #124 | 网关、RPC 重试风暴、幂等 |
| [`context-compaction`](context-compaction.md) · 369 行 | 长上下文压缩如何区分「可压缩」与「摘要无效」，并保证证据原子写 | #217 #365 #368 #404 #590 | LLM 推理成本、缓存与预算 |
| [`session-resume-race`](session-resume-race.md) · 390 行 | 中断、换号与恢复之间的竞态：合成尾巴与重复任务 | #59 #94 #134 #264 #271 | 会话状态机、断点续传、幂等消费 |
| [`quota-ledger`](quota-ledger.md) · 215 行 | 额度耗尽与瞬时限流如何区分，账本与并发同步怎么不丢数 | #418 #432 #471 #552 #572 #579 | 分布式配额、计数器与一致性 |
| [`subagent-boundary`](subagent-boundary.md) · 196 行 | 子 Agent 与云端工具跨轮泄漏，封禁要落在哪一层 | #71 #216 #289 #352 #403 | 权限边界、最小暴露面 |
| [`identity-scrubbing`](identity-scrubbing.md) · 360 行 | 合成身份与内部提示词混进出站历史，脱敏边界与还原顺序 | #595 #599 #602 #605 #630 #631 | 数据出境清洗、日志脱敏 |

## 每簇对应题号（M2 样张 + M3 扩量，共 42 题）

| 簇 | 题号 | 域 |
| :--- | :--- | :--- |
| gateway-502-retry | q01 q02 q13 q14 q15 q16 q17 | backend |
| session-resume-race | q03 q04 q23 q24 q25 + q26 q27 | backend + ai-agent |
| quota-ledger | q05 q06 q28 q29 q30 q31 + q32 | backend + ai-infra |
| context-compaction | q07 q08 q18 q19 q20 q21 q22 | ai-infra |
| identity-scrubbing | q09 q10 q38 q39 q40 q41 q42 | ai-infra |
| subagent-boundary | q11 q12 q33 q34 q35 q36 q37 | ai-agent |

答案里的数字口径统一采用就地 [A]-[F] 标注，独立的「数字来源对账表」不作硬性要求（q17 与 q33-q37 已自行补表，算加分）。

## 归簇方法学三个坑（本轮实测得出，后续核证必看）

1. **行号口径**：一律以素材仓 HEAD `678e919` 工作树为准；引用提交态行号要写成「提交态 <sha> 为 :N」，否则同一符号会出现两套行号（实例：`m365.go` 的 wordIdentityReplacer 在 HEAD 是 :1038，在 dae0679 是 :818）。

2. **日期口径**：该仓 author 时区混用 -0700 / -0400 / +0800 / -0800。`git log --date=short` 按提交自身偏移归日，`--date=iso-local` 会被本机 TZ 改写，所以跳天结论只能用 `--date=raw` 的 epoch 差复核。实测有 4 条「跨 N 天」结论会随归日方式翻转（例：156cc3b 到 c34c1a4 按记录 5 天、按 UTC 6 天）。

3. **SHA 到 PR 映射**：commit message 括号里的编号多为 Issue 而不是 merge PR；`git log --merges --ancestry-path` 对 squash 合入会误判（实例：51eb596 被误判成 PR #254，实为 #216）。权威口径用 `gh api repos/<org>/<repo>/commits/<sha>/pulls`。

## 泄密判定口径（收口定案）

只看「## 参考方案」之前的段落。下列三类算硬泄：修复提交短 SHA、`文件:行` 代码锚点、终版函数/常量名。「## 防线」之后出现测试文件与用例名属模板要求，不计泄；现场日志字段与可观测常量（`prompt_bytes`、170000/120000 预算、`end_turn`、`continuation_hit`）属题干事据，保留。

按此口径对全库 42 道题干跑一次正则复扫（脚本逐文件定位「## 参考方案」行号再扫之前的段落）：硬泄 0 件，七段模板 42/42 齐，答案三档判定与扣分点 42/42 齐，非回环 IP / 邮箱 / token 扫描 0 命中。

## 归簇规则

1. 同一现象被反复修的，合并成一条时间线，不按 issue 顺序平铺。

2. 每簇必须标注「首版方案为何不够」，这是面试追问层的核心。

3. 只保留换系统仍成立的题；纯业务细节写进 `sources/`。

## 架构学习线

六簇的终版方案已二次提炼为 11 篇 ADR，见 [../adr/README.md](../adr/README.md)：每篇固定七段（背景约束 / 决策 / 落点 / 被否决方案与代价 / 防线 / 失效边界 / 可迁移模式），并标注来源簇与关联题号。
