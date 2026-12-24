# A27 · 参考答案：许可要绑一次意图，去重键不能来自客户端

> 对应题目：`questions/ai-agent/q27-interrupt-grant-scope.md`
> 素材：`clusters/session-resume-race.md`（源仓已删除，[C]/[D] 引自簇笔记，本批未重跑）
> 行号口径：一律 HEAD `678e919` 工作树；标「提交态」的行为 Issue 当时的行号，非 HEAD

## 真实根因

- **许可的作用域绑错了对象**：`9d0a79e`（PR #29 / Issue #29，2026-10-13，10 files, 951 insertions [A][B]）允许同线程排空旧回复后发改稿，但**许可归属与消费没管住** —— 许可被绑在「这条线程 / 这个会话」上，而不是「这一次消息意图」上。簇 §3.3 的原话是：上传回滚后上一轮还能拿它续写，重放会把 `Turns` 记多。

- **轮次计数在错误的时机推进**：重放一个已完成的轮次会加计数，而计数是后续判据的入参（首轮是否在途、改稿次数、去重键），一处漂移全线偏移。

- **去重键若来自客户端则不可信**：客户端可自造、可复用任意标识（重试壳与真意图共用同一个 ID）。服务端必须自己派生。

- **加改稿标记头是语义动作，不是文案动作**：对上游**从未收到**的那一轮加头，等于告诉模型「存在一个前轮」，把不存在的历史变成上下文。

## 为什么还漏

`950f473`（同 PR #29，2026-10-13，6 files, 323 insertions [A][B]）把许可绑到「一个消息意图」，成功恢复即消费，重放不计数。时间线「为什么还漏」列写的是：**还没有宽限期，迟落地会双份**。

也就是说，许可作用域修好之后，**时间维度**的漏洞仍在：上游迟到接收时，抢先重发会出两份回复。这一条要等到 `d97ad3f`（PR #66 / Issue #59，2026-10-13，7 files, 411 insertions [B]）落 3 s 宽限才闭合。

## 取舍结论（对应题干方案表）

| 方案 | 结论 | 依据 |
| :--- | :--- | :--- |
| A 许可绑一个消息意图，成功即消费 | 选 | 真身 `950f473`（[B]）；`ClientInterrupted` 在 `prepareCorrection` 内置回 `false`（`internal/proxy/agent_edit.go:240`，[C]） |
| B 许可带过期判据（绑当轮序号或前缀哈希） | 选（与 A 配套） | 锚点驱动：`editableAnchor`（`agent_edit.go:102-125`）先用 `EditPrefixHash` 再用 `ConvHash`（[C]） |
| C 去重键服务端确定性派生 | 选 | `ClientMessageID` 由 `threadID\|correct\|count\|convHash` 派生（`agent_edit.go:270`，[C]），重放天然不增轮次 |
| D 去重键取客户端消息 ID | 不选 | 客户端可自造、可复用；重试壳与真意图无法区分 |
| E 轮次计数只在确认接收后推进 | 选（原则） | 计数是被判据复用的入参，推进时机必须与「一次意图 = 一次上游发送」对齐 |
| F 中断后一律加改稿标记头 | 不选 | 未落地的轮上游从未收到，加头让模型以为存在前轮；真身保持 `agentModeNew` 且不加头（`agent_edit.go:220,243-249`，[C]） |
| G 未落地轮保持新建模式、不加头，按证据分流三态 | 选 | `correctionSendUnconfirmed`（`:287`）/ `unconfirmedSubmit`（`:308`）/ `unconfirmedFirstTurn`（`:317`）（[C]） |
| H 回滚绑定另建新线程 | 不选 | 破坏「一个终端会话 = 一个上游线程」不变量，丢历史引用能力（Issue #11 验收第 1 条 [E]） |

## 关键机制（终版可回读锚点）

- 许可一次性消费：`ClientInterrupted` 在 `prepareCorrection` 内置回 `false`（`internal/proxy/agent_edit.go:240`，[C]）

- 幂等键派生：`ClientMessageID` = `threadID|correct|count|convHash`（`agent_edit.go:270`，[C]）—— 确定性而非随机 UUID，换连接仍命中

- 不加头：`prepareCorrection(maxSeq, false)` 保持 `agentModeNew`（`agent_edit.go:220,243-249`，[C]）

- 迟落地升级为排空：`promoteLateAcceptedToCorrection`（`agent_edit.go:170`，调用点 `agent_thread.go:1782`，[C]）

- 宽限窗内只允许原样重试：`correction_pending`（`agent_thread.go:1855-1861`，[C]）

- 计数不变量用例：`TestAgentReplayCompletedTurnDoesNotGrowTurns`（`internal/proxy/agent_edit_test.go:274`，[C]）；该文件共 11 个用例，钉「中断许可消费」与「重放不增 turns」

## 三档判定

- **初级**：能说出「重发要带幂等标识，否则会落两份」，并知道计数不能重复加。
  典型不足：把去重键交给客户端，或只答「加锁」。

- **中级**：能把许可作用域说清（一次消息意图，不是线程也不是会话），并解释「过期续写」与「重放计数漂移」为何同源；能给出确定性派生去重键的方向（业务前缀 + 内容哈希），并解释随机 UUID 为何换连接即失效。
  加分：能指出「加改稿标记头」是语义动作，对未落地轮反而制造假历史。

- **高级**：能给出三态分流（从未落地 / 已接收但回执丢 / 已接收且迟到）并说明每态对许可与计数的不同处理；能说清宽限窗内「只允许原样重试」与窗外「改发新内容」的分界，以及窗外改发靠什么不重复投递；能指出首轮在途判据的偏窄失效（`lostReplyReplacedAt` 要求 `Turns == 0 && Prev == nil && !PendingFollowUp`，`agent_edit.go:159`，[C]，同身份键并发子代理会被拖到 28.4 s 后才报分叉，[E]）。
  最佳表现：能区分「去重键」与「许可」是两件正交的事 —— 键解决重复投递，许可解决越权续写；只做其中一个会留下另一个洞。

## 追问参考答案

**1. 上游不提供按消息标识去重**

- 服务端派生的键仍有用：它让**服务端自己**能识别重放（同一键 = 同一意图），从而在提交前就决定不重复发送、且不增计数。

- 剩下风险：上游已接收但回执丢时，服务端无法证明，只能靠转录证据（`promoteLateAcceptedToCorrection`，[C]）。该办法的失效条件是转录读取本身失败或延迟超过宽限窗。

**2. 换到支付 / MQ**

- 支付：预授权凭证的作用域必须绑到「一笔订单意图」，不是绑到用户或卡；绑错会出现「上一笔的授权被下一笔复用」，与本题的过期续写同型。

- 去重键来自客户端 SDK：客户端重试会换 ID（防重失败）或复用 ID（把改后的新意图当重放丢掉），两种都出过事故；服务端派生（`order_id + attempt_kind`）可同时挡住重试壳与真意图。

- MQ 去重表：键必须含「意图身份 + 意图版本」，只含消息 ID 挡不住改后的新意图。

**3. 容忍过期许可 vs 要求用户重发**

- 判据：可回滚性。过期许可被复用会污染上游线程历史（不可回滚），要求用户重发只损失一次交互（可回滚）。

- 可观测指标：许可被消费时是否仍能对上本轮锚点（`EditPrefixHash` / `ConvHash`）。对不上即说明作用域绑错，这个计数应恒为 0。

**4. 加头 vs 伪造历史尾巴**

- 同类：两者都是「让模型相信一个不存在的历史」。加头是服务端自己造，伪造尾巴是客户端造。

- 分类标准：只要改写的是**模型可见的上下文**且目的是绕过真实历史约束，都属同一类；差别只在信任边界位置（服务端内部 vs 客户端输入）。

## 实跑与凭据口径

簇笔记 §5.2 当轮实测（[D]，本批未重跑，源仓已删除）：

```bash
go test ./internal/proxy -run "TestAgentInterrupted|TestAgentEdit" -count=1
go test -race ./internal/proxy -run "TestAgentInterrupted|TestAgentEdit|TestAgentTitle|TestHedgedPoll" -count=1
```

- 全量匹配：`ok notion-manager/internal/proxy 4.852s`；`-race`：`ok ... 4.354s`，exit 0

- 具名用例（[C]）：`TestAgentReplayCompletedTurnDoesNotGrowTurns`（`agent_edit_test.go:274`）、`TestAgentInterruptedEditAckLostThenRestartNoDuplicate`（`agent_edit_resume_test.go:222`）；迟到落地不重发用例的落点沿用已定稿 `answers/backend/q03-unconfirmed-turn-resume.md` 的引用

- [E] 清单（未复测，不得当事实外推）：上传回滚后上一轮仍能续写、重放把 `Turns` 记多（Issue #29 / 簇 §3.3）；并发子代理被拖到 28.4 s 后报分叉（`docs/pitfalls/03` 第 45 项）

## 扣分点

- 把「客户端中断」当一次性事实写进长期字段，不清除、不绑作用域

- 用客户端可自造、可复用的字段做去重键，然后在服务端叠判空与重试

- 轮次计数在发出请求时就推进，使重放污染所有以它为参的后续判据

- 一律加改稿标记头，不区分「从未落地」与「已接收但回执丢」

- 用回滚绑定 / 新建线程消除状态不一致，破坏「一个会话对应一条上游线程」的不变量

- 测试只断言最终返回正常，不看上游调用次数与计数差值，等于没测幂等

## 可迁移性

一句话：只要「一次授权 / 一次意图」被绑到比它更长寿的对象上，且「去重键由不可信方提供」，过期复用与重放漂移就会同时出现；换支付预授权、MQ 去重表、任务重试同型。
