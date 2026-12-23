# A03 · 参考答案：未确认轮次的三态分流

配套题目：`questions/backend/q03-unconfirmed-turn-resume.md`

来源：真实仓 `notion-code-bridge`，簇笔记 `clusters/session-resume-race.md`

口径标签：`[A]` git log、`[B]` git show、`[C]` 读源码行号、`[D]` 实跑命令、`[E]` 仅 Issue 记录未复测

时间与行号：行号一律以 HEAD `678e919` 为准，日期取 author date（该仓混用 -0700 与 -0400，UTC 归一后逐条不变）

---

## 根因结论

`submitting` 一个状态里塞了三种语义完全不同的情形，而等待循环只认「完成 / 出错」两个出口（`agent_thread.go:1799-1877`，`[C]`）。

三种情形必须分开处理：

1. **从未落地**：取消发生在 `sendEventToAgentThread` 返回之前，上游根本没收到，转录恒 `idle` 且无新实体

2. **已接收但回执丢**：上游已收下，`state` 停在 `submitted`，回复在代理侧断流中丢了

3. **已接收且迟到**：取消后请求仍可能晚一点落地，此时抢先重发就会出现两份回复

现象对照（`[E]`，Issue 现场记录，本会话未复现）：

- 情形 1 表现为改字重发挂死后报 `502 [bridge:pending]`

- 情形 3 表现为恢复后再输入报 `400 [bridge:diverged]`，且此后每次请求同样报错

真实收口（`[B]` + `gh api` 核实 PR 归属）：

- `d97ad3f`（2026-10-13，PR #66 / Issue #59，7 files, 411 insertions）落 `agentUnconfirmedGrace`

- `f053327`（PR #49 / Issue #17）先解决情形 2，`[C]` 见 `agent_edit.go:146-163`

- `b1e5fa1`（2026-10-14，PR #95 / Issue #94，5 files, 283 insertions）把同一判据铺到工具轮并加单次轮询独立超时

---

## 取舍结论（对应题干方案表）

| 方案 | 结论 | 依据 |
| :--- | :--- | :--- |
| A 取消即视为未送达，直接改发 | 不选 | 迟到落地会产生两份回复，只有「持续无证据」成立时才能用 |
| B 一律先要求原样重试 | 不选 | 用户已经改字，原样重试永不发生，会话死锁 |
| C 转录证据 + 时间窗分流 | 选 | 三态各自闭环，重放不增轮次。落点 `agent_edit.go:170,240,270` 与 `agent_thread.go:1855-1861` |
| D 丢绑定新建线程 | 不选 | 违反「一个会话 = 一个线程」不变量，丢历史引用能力 |

时间窗的真身是 `agentUnconfirmedGrace = 3 * time.Second`（`agent_recovery.go:87`，`[C]`），宽限窗内回 `correction_pending`，窗外才改发新内容。

---

## 三档判定

### 初级（答到这些算及格）

- 认出「状态没推进」而不是「上游没响应」是主线索

- 提出对未确认请求先探测再决定，而不是一上来就重发

- 知道重发要带幂等标识，否则两次请求会落两份

达不到：只会说加超时、加重试、加日志。

### 中级（能进方案讨论）

- 明确拆出上面三态，并指出 `submitting` 与 `submitted` 的处理必须不同

- 给出「有界宽限 + 转录证据」的组合：宽限窗内只允许客户端原样重试那一次，窗外且证明无接收才改发新内容

- 能引用真实约束：`agentUnconfirmedGrace = 3 * time.Second`（`agent_recovery.go:87`，`[C]`），宽限窗内返回 `correction_pending`（`agent_thread.go:1855-1861`，`[C]`）

- 知道中断许可必须一次性消费：`ClientInterrupted` 在 `prepareCorrection` 里置回 `false`（`agent_edit.go:240`，`[C]`）

### 高级（可给满分）

- 指出「迟落地」的正向保护：转录证明已接收时把 `submitting` 升级为 correction 排空，而不是回滚（`promoteLateAcceptedToCorrection`，`agent_edit.go:170`，调用点 `agent_thread.go:1782`，`[C]`）

- 指出幂等键是确定性派生而非随机：`threadID|correct|count|convHash`（`agent_edit.go:270`，`[C]`），所以重放天然不增轮次

- 能说出这套判据被误判的代价与真实反例：`lostReplyReplacedAt` 的首轮在途条件偏窄（`agent_edit.go:159`，`[C]`），同身份键并发子代理会被拖到 28.4 s 后才报分叉（`[E]`，pitfalls 第 45 项）

- 主动给出「不改的真实损失」对比：收紧判据曾把正常改稿流一并拒掉（`[E]`，Issue #29 原话 `this is a normal Claude Code flow`）

---

## 追问链参考答案

### 追问 1（宽限依据与失效）

- 3 秒不是推导值，是实测折中：`[E]` 里给出 `go test` 用例名 `TestAgentInterruptedEditUnconfirmedCorrectionRecoversAfterGrace`（`agent_edit_resume_test.go:890`，`[C]`），说明它是被测试锁住的行为常数

- 失效条件：真实网络里「取消后仍落地」的延迟超过宽限，则先按未接收改发，旧请求随后落地，产生两份上游回复

- 可证明手段：把 `agentUnconfirmedGrace` 在测试里改大 / 改小跑同一条注入迟到落地的用例（`TestAgentInterruptedEditDuringSubmittingLateLandingIsNotResent`，`agent_edit_resume_test.go:657`，`[C]`）

- 诚实边界：这个数没有跨地域分布支撑，属于单点经验值（簇笔记 6.1 第 1 条）

### 追问 2（换系统的变体）

- 消息队列：情形 1 等于 publish 未 ack 且 broker 无记录，可安全重投

- 情形 2 等于已 commit 但回执丢，只能重投并由消费端去重

- 情形 3 等于排空 stale 消息只推进 offset，不触发业务副作用

- 关系库：等价于「事务提交结果未知」，必须用业务唯一键 + 幂等表判重，而不是靠客户端重连时序

- 缓存 / RPC 网关：幂等键必须由请求内容派生（这里是历史哈希），随机 UUID 一旦换连接就失效

### 追问 3（取舍）

- 短宽限把风险留在数据面（重复回复），长宽限把风险留在体验面（用户等）

- 参考实现选了「先保数据面、用一次性许可兜体验面」：窗外才放行，且放行时不再要求等待旧轮完成

---

## 防线参考答案

测试层（`[D]` 本会话当轮实跑，非引用旧记录）：

```bash
go test ./internal/proxy -run "TestAgentInterrupted|TestAgentEdit|TestAgentThread|TestAgentSeq|TestAgentCloudInterrupted|TestAgentTitle" -count=1
go test -race ./internal/proxy -run "TestAgentInterrupted|TestAgentEdit|TestAgentTitle|TestHedgedPoll" -count=1
go test ./internal/proxy -list "TestAgentInterrupted|TestAgentEdit|TestAgentThread|TestAgentSeq|TestAgentCloudInterrupted|TestAgentTitle" | grep -c "^Test"
```

实测输出：`ok notion-manager/internal/proxy 4.852s`、`ok ... 4.354s`（`-race`），匹配 57 个测试，均 exit 0。7 条具名用例单跑 `-v` → 7 PASS / 0 FAIL，`ok ... 1.474s`。

关键断言（`[C]` 读文件确认存在）：

- `TestAgentInterruptedEditAckLostThenRestartNoDuplicate`（`agent_edit_resume_test.go:222`）→ 丢回执 + 重启不产生第二次投递

- `TestAgentReplayCompletedTurnDoesNotGrowTurns`（`agent_edit_test.go:274`）→ 重放不增轮次

- `TestAgentSubmittedTurnLostThenMergedNewPromptConverges`（`agent_recovery_test.go:1314`）→ 合并新提问收敛到同一线程

埋点层：`[agent-turn-trace]` 的 `total_ms / submit_ms / poll_ms / polls / retries / err` 四元组可在不复现的情况下区分「死等」与「上游慢」（`[E]` 样本 `polls=17`，Issue #264）。

---

## 扣分点

- 只在报错点叠一层超时或重试，不去查「`submitting` 只有一个含义」这个隐含前提

- 把「转录 `idle` 且无新实体」直接等价于「上游一定没收到」，忽略迟到落地

- 说不清重放为何不能把轮次计数与 correction 次数记多

- 把宽限期当成可移植常数，不给出它的失效条件与观测手段

- 用「加日志观察」代替可机检断言，答不出测试名或埋点字段

- 主张「一律要求客户端重试」或「一律立即重发」单一策略，不区分三态

---

## 可迁移性

成立：三态划分、确定性幂等键、有界宽限、排空不投递这四条只依赖「服务端有状态 + 客户端可重放 + 中间层看不到取消」，换 MQ / 关系库 / RPC 网关均成立。

不成立：3 秒、15 秒（`agent_recovery.go:94`）、170,000 字节（`agent_size.go:25`）这些具体数值属于该上游特性，换系统必须重新量。
