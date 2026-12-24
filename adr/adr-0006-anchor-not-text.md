# ADR-0006 · 续接判据锚点化，客户端可控输入一律不可信

- 状态：已采纳（2026-10-13 至 10-14）
- 来源簇：[session-resume-race](../clusters/session-resume-race.md)
- 收口：`d97ad3f`（PR #66）定锚点判据，`b1e5fa1`（PR #95）铺到工具轮
- 关联题：q04 q26 q27

## 先说人话

要判断「这次请求带来的历史，是不是我上次那份」。麻烦在于客户端不老实：它会自己编一段假的对话尾巴，会留下没有锚点的工具轮，还会拿同一个会话号并发发辅助请求。

靠文字匹配一定输，因为客户端改一次措辞就对不上了，这种事已经发生过两次。

做法：判据换成服务端自己能验的指纹（前缀哈希、会话哈希），并且凡是客户端能控制的输入，一律不当证据用。

## 背景与约束

续接要判断「客户端这次带来的历史，是不是我上次那份」。

客户端会自己伪造历史尾巴（`--resume` 的合成对），会留下无锚点的工具轮，还会用同一个 `session_id` 并发发辅助请求抢绑定。

## 决策

续接判据必须是服务端可验的锚点（前缀哈希 + 会话哈希），不能是文案匹配。

客户端可控输入一律不可信，包括它自造的历史尾与它自带的请求标识。

## 落点

| 要点 | 实现 | 位置 |
| :--- | :--- | :--- |
| 锚点优先 | `editableAnchor` 先用 `EditPrefixHash`，再用 `ConvHash` 定位可编辑前缀 | `agent_edit.go:102-125` |
| 尾巴形状白名单 | `editableReplacementTail` 只允许「纯用户消息 + 合成助手」尾 | `agent_edit.go:28-41` |
| 合成尾剥离 | `stripSyntheticResumeMessages` 四处调用，不动哈希链 | `agent_edit.go:43-77`，调用点 `agent_thread.go:1005/1022/1076`、`agent_binding.go:296` |
| 工具轮也留锚点 | `setAgentEditableTurn` 新增 `last.Role == "tool"` 分支，前缀推到 `len(ns)` 并记哈希 | `agent_edit.go:95-99` |
| 换号不 fork | `supersededByOtherAccountLocked` 双判据：`ConvLen` 领先且 `UpdatedAt` 更晚 | `agent_binding.go:842-858` |
| 历史工具别名兼容 | `resolveHistoricalOpenAIToolAlias` | `openai.go:522`，调用点 `:3200` / `:3226` |

## 被否决的替代方案

| 方案 | 为什么不够 |
| :--- | :--- |
| 按文案匹配客户端历史 | 客户端改一次措辞即失效，同类漂移已发生两次（2.1.280 → 2.1.303） |
| 用 `tools=0` 猜哪条是辅助请求 | 误判正常小请求，造成主会话被放弃 |
| 放宽 `validFollowUp` 让绑定更容易命中 | 把污染会话也放进来，与 ADR-0002 直接冲突 |
| 靠时间戳单判据接管 | 时间戳不是版本，跨号并发会错接管 |

## 防线

- `agent_title_test.go` 12 个用例，`:314` 断言被放弃的辅助请求不 wedge 主会话。
- `agent_seq_test.go` 5 个用例钉小数序号解码与旧整数 state 兼容。
- `cloud_agent_test.go` 5 个用例：`interrupted` 单独上报、同线程续跑、旧结果冻结。

## 失效边界

1. `syntheticResumePrompt` / `syntheticResumeReply`（`agent_edit.go:16-17`）仍是字面常量，客户端改措辞即失效。
2. 文档与实现脱钩：`docs/pitfalls/03-session-and-recovery.md:12` 写的 `unacceptedHelperSuperseded` 在全仓 Go 源码零命中，真身是 `unacceptedTurnSuperseded`（`agent_binding.go:1177`）+ `rebindCandidate`（`:1106`）。
3. 远端未回归：终版验收只在本地，跨网关部署留待夜间批量。

## 可迁移模式

等价于事件溯源里的 snapshot 校验、去重键不得来自客户端、回调携带的 `X-Request-Id` 可能是重试壳。

只要「服务端有状态 + 客户端可重放任意前缀 + 中间层看不到取消」三条同时成立，本 ADR 换系统仍成立。
