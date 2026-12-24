# ADR-0002 · 提交即污染，重放资格从上游是否写脏推导

- 状态：已采纳（2026-11-02，回滚后定案）
- 来源簇：[gateway-502-retry](../clusters/gateway-502-retry.md) · [session-resume-race](../clusters/session-resume-race.md)
- 收口：`29e96df`（PR #619）撤销同日 `e9cc8fe`（PR #617）的保留绑定方案，间隔 493 秒
- 关联题：q02 q27

## 先说人话

客户端遇到 502 会原样重发一次请求。有个看起来很顺的想法：把会话绑定留着，这样重发还能接上同一次对话。

结果续接成功率 100%，答案却稳定是错的。因为前一次重答已经把错误内容写进上游的会话里了，绑定留得越准，后面每一轮都在错内容上续写。

结论只有一句：只要内容已经送到上游，就不存在「重放」这回事，只能当它被污染了。

## 背景与约束

增量会话需要 `bindKey` 才能命中同一远端会话。客户端遇到 502 会原样重发，于是出现一个诱人但错误的想法：重答时保留绑定，让客户端重发能续上同一会话。

## 决策

一旦请求已被上游接受，就不得假定可原样重放。

重放资格不能由「有没有拿到错误码」推导，必须由「上游是否已被写脏」推导。本仓用一个谓词把这条判据固化：`wasSubmitted()`。

## 落点

- `internal/proxy/word.go:1224` 的 `if fallback || meta.wasSubmitted() {`，是回滚后恢复的那道门。
- 同一批三连提交构成完整证据链：`a3e9b15`（PR #507 引入保留）→ `e9cc8fe`（PR #617 原地恢复并驱逐脏连接）→ `29e96df`（PR #619 撤销保留绑定）。
- 断言侧同步回退：signal 数量从 4 改回 3（turn1 + turn2_attempt1 + turn2_attempt2），`signalConns` 断言 `1 / 1 / 2`（attempt=1 复用旧连接，attempt=2 驱逐后拨新连接），三次都保持 `isNew=false` 且 `convID` 不变，并断言 attempt=2 只发增量 delta，不再重放首轮全量历史。

## 为什么这是真缺陷

保留绑定之后续接率是 100%，但答案稳定错。

两次原地重答已经向远端 `convID` 提交并写入了两轮错误回复，保留绑定等于把污染固化下来，后续每一轮都在错历史上续写。

「提交成功」与「回复正确」是两件事，这正是本簇最贵的一课。

## 被否决的替代方案

| 方案 | 为什么不够 |
| :--- | :--- |
| 保留 bindKey 让客户端重发命中同会话 | 固化污染，续接率 100% 而答案稳定错 |
| 整轮丢弃重来 | 丢用户已提交的内容，代价大于错误回复 |
| 只收紧提示词措辞让模型别复述错误 | 把正确性押在文案上，无确定性判据 |
| 删掉上游工具声明 | 影响面超出本问题，且不改写脏事实 |

## 防线

- `TestIssue616IncrementalInPlaceRecoveryEvictsDirtyWSAndStripsSuggestions`（`word_continuation_test.go:1885`）钉死驱逐与不重放。
- `TestAgentRecoveryTransientCursorPageErrorIsPendingAndNeverResubmits`、`TestAgentRecoveryUnreadableNewestPageNeverFailsTurnOrResubmits`（`agent_recovery_test.go:831` / `:1066`）保证读不到也绝不重投。
- 契约层：`x-should-retry` 在生产侧只有两个写入点（`agent_recovery.go:517` 设值，`:519` 在可重试时补 `retry-after: 5`），测试侧 26 处断言分布在 6 个文件。

## 失效边界

`bindKey`、`convID`、WebSocket 连接池驱逐的具体粒度不可迁移，那是 Word 渠道专属实现。

能迁移的只有「提交即视为污染」这条判据本身，落地时要重新找「写脏信号」。

## 可迁移模式

等价于事务语义里的「已提交不可重放」，也适用于消息消费的 ack 之前不得重投、支付接口的幂等键必须由服务端派生而非客户端提供。

配合 ADR-0005 的确定性幂等键使用：先判定是否已提交，再决定是重放还是排空。
