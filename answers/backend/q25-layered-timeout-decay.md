# A25 · 参考答案：等待循环缺出口，而四层时长没人对齐

> 对应题目：`questions/backend/q25-layered-timeout-decay.md`
> 素材：`clusters/session-resume-race.md`（源仓已删除，[C]/[D] 引自簇笔记，本批未重跑）
> 行号口径：一律 HEAD `678e919` 工作树；标「提交态」的行为 Issue 当时的行号，非 HEAD

## 真实根因

- **等待循环的退出条件与实际状态不匹配**：绑定停在 `submitting`，而等待循环的退出条件要求 `done == true` 或 `err != nil`。远端根本没收到时 `session.status` 恒为 `idle` 且无新实体，两个条件永不成立，代理以 100 ms 间隔死轮询到上游 504（循环真身 `internal/proxy/agent_thread.go:1799-1877`，[C]）。

- **单次调用与整轮没有各自的界**：修完之前，一次挂住的 poll 可以吃满整轮预算。`b1e5fa1`（PR #95 / Issue #94，2026-10-14，5 files, 283 insertions [B]）补的就是单次 poll 独立 15 s 超时。

- **四层时长各写各的**：客户端重试次数与间隔、部署侧整轮超时、仓内默认值、单次调用上限，没有任何一处记录它们之间的不等式关系。

- **口径分叉已经发生过一次**：Issue 里的 180 s 是当时部署的 `timeouts.inference_timeout` 现场值，仓内默认实为 600 s（`internal/proxy/config.go:169`，[C]）。簇笔记明确写「两者不能混用」。

## 为什么还漏

死等的根因定位在 Issue #59 正文，引用的是**提交态**行号而非 HEAD：`internal/proxy/agent_binding.go:265`、`agent_thread.go:512-546`、`agent_edit.go:114-121`（[E]）。

补完出口之后仍留两条尾巴：

- **宽限是拍下来的常数**：`agentUnconfirmedGrace = 3 * time.Second`（`internal/proxy/agent_recovery.go:87`，[C]），跨境抖动让迟落地超过 3 s 时仍可能出现两份回复，代码只保证窗口内不重排（簇 §6.1 第 1 项）。

- **绝对时长判据换个渠道就再腐**：余波 `899f3e4`（2026-11-01，Issue #570 [A][B]）仍在修「提交前绑定被 120 s 缓冲首字超时清掉」，并新增 `word_continuation_test.go` +308 行。距主链终修（2026-10-19）已过去一个多月，簇笔记的判断是「该状态机的失败面会随新接入渠道继续外扩」。

## 取舍结论（对应题干方案表）

| 方案 | 结论 | 依据 |
| :--- | :--- | :--- |
| A 补全死等循环退出条件 | 选（必要不充分） | 死等的直接原因是出口条件与状态不匹配（`agent_thread.go:1799-1877`，[C]）；但只补出口不设单次界，仍会被一次挂住的 poll 吃满整轮 |
| B 单次调用独立短超时 | 选 | 真身 `agentPollAttemptTimeout = 15 * time.Second`（`internal/proxy/agent_recovery.go:94`）、`agentSubmitAttemptTimeout = 25 * time.Second`（`internal/proxy/agent_recovery.go:95`），[C] |
| C 整轮等待改成证据推进的有界等待 | 选（主修） | 三态区分 + 3 s 宽限（`agentUnconfirmedGrace`，`agent_recovery.go:87` [C]）；宽限窗内回 `correction_pending` 要求原样重试，窗外才改发（`agent_thread.go:1855-1861` [C]） |
| D 部署侧超时统一改回仓内默认 | 不选 | 现场值与默认值哪个对，取决于上游真实尾延迟，簇笔记未给分布；改回去等于用另一个未标定的数 |
| E 时长收敛到一处 + 文档对照表 | 选（配套） | 180 s / 600 s 已经分叉过一次（[C]+[E]），对照表是最便宜的门禁 |
| F 埋点拆提交 / 轮询 / 次数 / 重试 | 选 | 真身 `[agent-turn-trace]`：`total_ms / submit_ms / poll_ms / polls / compacted / retries / err`（[C]） |
| G 用客户端 `attempt n/N` 反推服务端等待 | 不选 | 客户端次数是它自己的策略，不是服务端在途时长的证据；把它当判据等于把可用性绑到闭源客户端的版本 |

## 关键机制（终版可回读锚点）

- 三态判据：`correctionSendUnconfirmed`（`internal/proxy/agent_edit.go:287`）、`unconfirmedSubmit`（`:308`）、`unconfirmedFirstTurn`（`:317`），配 `agentUnconfirmedGrace`（`internal/proxy/agent_recovery.go:87`），用在 `agent_thread.go:1814` 与 `:1856`（[C]）

- 迟落地升级：`promoteLateAcceptedToCorrection`（`agent_edit.go:170`，调用点 `agent_thread.go:1782`，[C]）

- 可重试语义出口：`x-should-retry` 头统一在 `agent_recovery.go:517` 写，字段注释在 `agent_recovery.go:354` 明确「true 仅代表同一请求可恢复」（[C]）

- 报错分类演进：`rejected` 从 Issue #116 的一刀切可重试，收敛为按底层 HTTP 状态判定（401 / 403 不重试），现见 `agent_recovery.go:445-446`（[C]）

- 有界性用例：`internal/proxy/agent_poll_test.go` 7 个用例，钉「挂死 poll 有界」与「H2 transport 换池」（[C]）

## 三档判定

- **初级**：能说出「等待循环没有出口，所以耗满了最大的那个超时」，并给出加出口 / 加单次超时的方向。
  典型不足：只回答「把超时调大」或「把超时调小」。

- **中级**：能拆出三层超时（整轮、单次调用、轮询循环）并写出它们的不等式；能指出「客户端重试次数 × 间隔」与「服务端在途时长」的乘积关系；能说明为什么 180 s 与 600 s 不能混用。
  加分：主动要求把埋点拆成提交耗时 / 轮询耗时 / 轮询次数 / 重试次数，而不是一个总耗时。

- **高级**：能把「等待由证据推进」讲成结构（宽限窗内只允许原样重试、窗外且证明无接收才改发、转录证明已接收则升级为排空），并给出宽限常数失效时的可观测信号；能指出绝对时长判据换渠道即腐（真身 `899f3e4` 余波），并给出「三层不等式必须被断言而不是被文档约定」的具体写法；能说清传输层换池与请求层超时的耦合为什么要单独用例钉住。
  最佳表现：能区分「有界」与「正确」—— 有界只保证一定返回，不保证返回的是对的，因此必须与幂等键（见 Q27）配套。

## 追问参考答案

**1. 尾延迟超过宽限窗**

- 产出：先按未接收改发新内容，旧请求随后落地，上游出现两份回复。代码只保证窗口内不重排（簇 §6.1 第 1 项）。

- 发现信号：`[agent-turn-trace]` 的 `polls` 与 `retries` 组合，加上「同一会话在宽限窗后短时间内上游实体数翻倍」的计数。复现手段是把宽限常数在测试里改小，跑注入迟到落地的用例（用例名与落点沿用已定稿 `answers/backend/q03-unconfirmed-turn-resume.md` 的引用，本批未复跑）

- 诚实边界：3 s 没有跨地域分布支撑，属于单点经验值。

**2. 换到 gRPC / context 取消**

- 逐层递减：整轮 deadline 减去已耗时，剩余预算传给下游调用；这是 gRPC deadline propagation 的标准做法，能避免「上游已放弃、下游仍在算」。

- 中间层看不到 socket 取消时：本簇正是这种情形（网关只能靠断连路径写下的标记推断），deadline 传播只对「上游自己还握着 context」有效，对「上游已收下但回执丢」无能为力 —— 那一路只能靠转录证据（`promoteLateAcceptedToCorrection`，[C]）。

**3. 多等 15 秒 vs 快速失败交给客户端重试**

- 判据是幂等键是否覆盖该轮：覆盖时快速失败安全（重试命中同一去重键），不覆盖时快速失败等于把重复投递交给运气。

- 本簇两者都做了：宽限窗内回 `correction_pending` 要求原样重试（不覆盖内容变更），窗外改发新内容（由确定性幂等键 `threadID|correct|count|convHash` 兜住，`agent_edit.go:270` [C]）。

**4. 后台周期任务享受同一套重试预算**

- 放大路径：周期任务与用户请求共用超时与并发上限时，一次上游变慢会让 N 个后台任务各占一份预算，客户端重试再乘一层。

- 该不该享受：不该与用户请求同级。后台任务应走独立绑定（真身 `6d399cc`，PR #25 [A]）与更低的重试优先级，否则它会把用户请求挤到 409。

## 实跑与凭据口径

簇笔记 §5.2 当轮实测（[D]，本批未重跑，源仓已删除）：

```bash
go test ./internal/proxy -run "TestAgentInterrupted|TestAgentEdit|TestAgentThread|TestAgentSeq|TestAgentCloudInterrupted|TestAgentTitle" -count=1
go test -race ./internal/proxy -run "TestAgentInterrupted|TestAgentEdit|TestAgentTitle|TestHedgedPoll" -count=1
```

- 结果：`ok notion-manager/internal/proxy 4.852s`、`-race ok ... 4.354s`、匹配 57 个测试，exit 0

- 具名用例：`TestAgentInterruptedEditUnconfirmedCorrectionRecoversAfterGrace`（`agent_edit_resume_test.go:890`，[C]）；迟到落地不重发用例的落点沿用已定稿 `answers/backend/q03-unconfirmed-turn-resume.md` 的引用

- 埋点样本（[E]，Issue #264 收尾记录，本轮未重放）：`total_ms=44308 submit_ms=13992 poll_ms=30303 polls=17 compacted=false retries=0`

- [E] 清单（未复测，不得当事实外推）：首轮改字卡 70–180 s（Issue #59）；线程 `7059c37e` 连吃 3 次 180 s（Issue #94）；开场连报 10 次 409、`attempt 4/10`（Issue #61）

## 扣分点

- 用调大超时解决「循环没有出口」，把死等变成更长的死等

- 只设整轮超时，不给单次调用与轮询循环各自设界

- 把绝对时长写死在判据里，既不记录它来自哪一层配置，也不为新渠道留重新标定的口子

- 埋点只有总耗时，导致下一轮同类故障把排障流程重走一遍

- 忽略「客户端重试次数 × 间隔」与「服务端在途时长」的乘积，把重试风暴当偶发

- 拿现场部署值当仓内默认值引用（或反过来），用错口径推结论

## 可迁移性

一句话：只要「等待循环的退出条件依赖外部状态推进」且「整轮 / 单次 / 客户端重试三层时长各自为政」，死等与重试风暴就会在任何长轮询系统里重现；换 gRPC deadline、MQ 消费超时、爬虫重试同型。
