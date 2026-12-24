# ADR-0005 · 未确认发送拆三态 + 有界宽限 + 确定性幂等键

- 状态：已采纳（2026-10-13）
- 来源簇：[session-resume-race](../clusters/session-resume-race.md)
- 收口：`d97ad3f`（PR #66，7 files / 411 insertions）+ `b1e5fa1`（PR #95，5 files / 283 insertions）
- 关联题：q03 q23 q25 q27

## 先说人话

用户点了发送，但服务端没收到回执。这时它只知道一件事：状态是「正在发送」。而实际有三种可能：根本没送到、送到了但回执丢了、送到了而且回复还在路上。

三种混成一个状态，就会出现两种恶果：要么死等到超时，要么重复回答。

做法：拆成三个状态各给出口，再给一个短的等待窗（当时定 3 秒），窗口内只允许原样重试那一次，重试用的标记由服务端自己算，不信客户端给的。

## 背景与约束

用户在提交瞬间改字或取消时，服务端只知道一个 `submitting`，而这一个状态实际混了三种语义：从未落地、已接收但回执丢失、已接收且回复迟到。

中间层看不到 socket 取消，客户端会原样重发，于是等待循环只有「完成 / 出错」两个出口时必然死等。

## 决策

三态拆开分别给出口，迟落地在宽限窗内一律当作同一次重试处理，幂等键由服务端确定性派生。

## 落点

| 要点 | 实现 | 位置 |
| :--- | :--- | :--- |
| 三态 | `correctionSendUnconfirmed` / `unconfirmedSubmit` / `unconfirmedFirstTurn` | `agent_edit.go:287` / `:308` / `:317` |
| 有界宽限 | `agentUnconfirmedGrace = 3 * time.Second`，用在两处等待循环 | `agent_recovery.go:87`，`agent_thread.go:1814` / `:1856` |
| 迟落地不重投 | 宽限窗内一律回 `correction_pending` 要求客户端原样重试那一次，转录证明已接收时升级为 correction 排空 | `agent_thread.go:1855-1861`，`promoteLateAcceptedToCorrection` `agent_edit.go:170` |
| 一次性权限 | `ClientInterrupted` 在 `prepareCorrection` 内置回 `false` | `agent_edit.go:240` |
| 确定性幂等键 | `ClientMessageID` 由 `threadID|correct|count|convHash` 派生，重放不增 `Turns` | `agent_edit.go:270` |
| 轮询独立超时 | 单次 poll 独立 15s，不被总超时吃掉 | `agent_recovery.go:94` |

## 被否决的替代方案

| 方案 | 为什么不够 |
| :--- | :--- |
| 把「续接被拒」翻译成「静默新建」 | 用户以为在续聊，实际开了新会话 |
| 一刀切收紧 | 正常改字流也被拒，误杀有效回合 |
| 中断许可可迁移复用 | 一个许可被多个回合消费，造成过期续写与计数漂移 |
| 去重键用客户端传入值 | 重试壳会带旧键，等于放弃幂等 |

## 防线

- `agent_edit_resume_test.go` 14 个用例，含 `:602`（中断改字后 resume 的合成消息）、`:890`（grace 后恢复）、`:222`（回执丢失后重启不重复投递）、`:763`（旧格式空 edit_prefix_hash 兼容）。
- `TestAgentReplayCompletedTurnDoesNotGrowTurns` 钉死重放不增计数。
- 当轮实跑：非 race `ok 4.852s`、`-race ok 4.354s`、`-list` 匹配 57 个测试、7 个具名回归逐条 PASS 整批 `ok 1.474s`（最短 0.00 s，最长 0.26 s），均 exit 0。

## 失效边界

1. 3 秒宽限是拍下来的常数，跨境抖动让迟落地超过 3s 时仍可能出现两份回复，代码只保证窗口内不重排。
2. 首轮在途判据偏窄：`lostReplyReplacedAt` 要求 `Turns == 0 && Prev == nil && !PendingFollowUp`（`agent_edit.go:159`），同 `clientKey` 的并发子代理会被误判，实测死等 28.4s 后因 `rec.RootHash != conv[1]` 报 diverged。
3. 存量脏 state 只做分支兼容，不做全量回填。

## 可迁移模式

等价于 MQ 的 publish 未 ack 与消费已提交但回执丢失，也适用于支付回调与断点续传。

三句可抄：有界宽限之后才判「不存在」、窗口内只允许原样重试、去重键用业务前缀派生而不是随机 UUID。
