# A02 · 你保留了会话绑定让客户端重试能续上，两天后为什么必须撤销

对应题目：`questions/backend/q02-committed-request-not-replayable.md`
取材：`clusters/gateway-502-retry.md`，真实语料 Issue #616 / PR #617 / PR #619（同期 #250、#319、#469）

**取数口径标注**：[A] `git log` ｜ [B] `git show --stat|shortstat|-S` ｜ [C] 读源文件 grep/sed/wc ｜ [D] 本会话实跑测试 exit 0 ｜ [E] 仅仓内文档记录未复测

代码行号一律以素材仓 HEAD `678e919` 为准；日期一律按 author date 的提交自身时区归日（该仓时区混用，实测 `e9cc8fe`/`29e96df` 为 `+0800`、`b21c428` 为 `-0400`、`59ddf13` 为 `-0800`），「同日」结论已复核为对 UTC 与 +0800 两种归日都成立；反之「`a3e9b15` → `29e96df` 共 2 天」按 `-0800` 归日会变 3 天，故本文一律用时间戳差值表述回滚间隔。

---

## 真实根因

**提交成功 ≠ 回复正确，而重放的前提是「上游状态没被这次尝试写脏」。**

网关对增量轮做的是**原地重答 2 次**：两次都通过同一条 `convID` 向上游提交了请求，并各自拿到一轮错误回复写进了远端会话。也就是说，返回 502 时，远端会话上下文里已经多了 2 轮脏内容，与客户端历史**已经失步**。

此时保留绑定，客户端「原样重试」命中的不是「一个还能救的会话」，而是**一个已被自己前两次尝试污染的会话**——于是偶发的 1 次 5xx 被固化成该会话的永久错误态，且每轮都往脏上下文上再叠一层。

这就是「命中率 100%、答案稳定错」的机制。保留绑定不是修坏了，它确实修掉了「重放全量历史」，但它把一个可恢复故障换成了不可恢复故障。

真实演进（10-31 到 11-02 共三刀，最后一刀是引入当天就回滚；跨度按 author date 记录时区归日）[A]：

| 日期 | SHA | PR/Issue | 动作 |
| :--- | :--- | :--- | :--- |
| 2026-10-31 | `a3e9b15` | 经 PR #507 | 首次引入「瞬时错误保留 continuation 绑定」 |
| 2026-11-02 | `e9cc8fe` | #616 / PR #617 | 原地自愈 + **502 保留 bindKey**，`5 files changed, 204 insertions(+), 8 deletions(-)` [B] |
| 2026-11-02 | `29e96df` | #616 / PR #619 | **同日撤销** bindKey 保留，与 `e9cc8fe` 仅隔 **493 秒（8 分 13 秒）** |

`docs/word-tool-recovery.md:102` 的原文是「2 次原地重答均失败返回 502 后清理已污染的绑定……因为 2 次原地重答均已向远端 `convID` 提交请求并写入了 2 轮错误回复，远端会话上下文已与客户端历史失步且处于污染态，仅在未提交上游前取消（`!meta.wasSubmitted()`）时保留绑定」[C]。本答案标题式的「提交成功不等于回复正确」是**笔记提炼，非仓内原文**。代码只动一个条件（HEAD 现状 `internal/proxy/word.go:1224-1225` [C]）：

```go
if fallback || meta.wasSubmitted() {
    globalWordThreads.delete(bindKey)
}
```

被撤销的写法是 `if fallback || (meta.wasSubmitted() && !meta.retriedInPlace)`。差别只有一段 `&&`，含义完全不同：**只要本轮已经提交过就一律视为不可重放**，仅在「尚未提交就被取消」时才保留绑定。

---

## 可机检的幂等判据

判据不是「有没有收到 200」，而是「**这次尝试是否已在远端产生副作用**」。本仓把它做成一个布尔位 `meta.wasSubmitted()`，由提交动作置位，清理分支只读它。

配套的第二条判据是「远端已不可信 → 宁可重开全量，也不要带污染续跑」。这两条合起来定义了重放资格。

---

## 填好的取舍表

| 方案 | 代价 | 为什么选 / 不选 |
| :--- | :--- | :--- |
| A. 502 时保留绑定，赌客户端重试原位救回 | 把偶发 5xx 固化成会话永久错误态；污染随轮次累积 | **否决（曾落地后被撤销）**。前提是「上游状态未被本次尝试写脏」，原地重答 2 次这个事实直接把前提打破 |
| B. 已提交过就一律清理绑定 | 客户端重试要走全量重放，成本与配额上升 | **选**。失效面是「一次变贵」，A 的失效面是「永久不可用」 |
| C. 只在未提交成功就被取消时保留 | 需要准确维护 `wasSubmitted` 语义 | **选，这是 B 的精确表述**。未提交即取消 = 远端无副作用 = 重放安全 |
| D. 给客户端返回不可重试标记 | 需客户端与所有中间层都尊重该头 | **选，且必须与 B/C 同时做**。本仓 `x-should-retry` 就是这条契约，写入点 `agent_recovery.go:517`，可重试时补 `retry-after: 5`（`:519`）[C] |
| E. 重试过程说明写进正文 | 说明会被回灌成模型输入并复述 | **否决**。`34247fc` 落地后被 `6904af6` / `9825734` 撤回 [A]；观测走响应头与日志 |
| F. 允许中间网关改写错误分类 / 吞头 | 重试语义被第三方决定 | **否决**。NewAPI `v1.0.0-rc.44` 正是吞掉流内 `event: error` 并丢弃 `x-should-retry: false`，导致客户端回退非流式再重发 [E]；只能靠补丁强制透传 |

---

## 防线（实际落位，可复跑）

### 幂等这条判据钉在测试里，观察的是三个可观测量

`internal/proxy/word_continuation_test.go:1885` `TestIssue616IncrementalInPlaceRecoveryEvictsDirtyWSAndStripsSuggestions` [C]，`29e96df` 同时改了它：

- **signal 计数**：从 4 个缩回 **3 个**（turn1 + turn2_attempt1 + turn2_attempt2），断言「客户端重试命中同一会话」这条路不存在了。
- **连接代次 `signalConns = 1 / 1 / 2`**：attempt=1 复用池里的旧连接，attempt=2 先 `evict` 再拨**全新** WebSocket——脏连接必须驱逐，这是「重放前先把载体换掉」。
- **`convID` 与 `isNew` 不变 + 不重放全量**：断言 attempt=2 的 query 里不含首轮唯一串 `FIRST_TURN_UNIQUE_616`，只含增量 delta + `Format correction`。

三条合起来是一条确定性断言：**原地自愈只允许发生在「未提交到远端」的语义域内，一旦提交过，测试必须证明绑定被清理。**

### 跨层的机器可读契约

`x-should-retry` + `retry-after` 两个头，本会话实测在测试里有 **26 处断言、分布在 6 个文件** [C]（`upstream_error_class_test.go:108-109`/`:314-315`、`agent_summary_validation_test.go:117`、`openai_test.go` 8 处、`agent_recovery_test.go` 7 处、`agent_size_test.go` 5 处）。

被中间层吞掉的兜法不是「祈祷透传」，而是**在网关侧不制造依赖**：`ShouldRetry` 为假时，错误体本身带 `[bridge:malformed_tool_call]` 之类的确定性说明，并明确「本次未执行任何本地工具、**未重发请求**」，让重放的决策依据在响应体里也有一份 [C]。

### 错误分类的防错标

- `01db67f`（refs #319）[A]：不能因为「允许重试」就把 `400 / UserValidationError` 改报 `rate_limit_exceeded`（`docs/agent-thread-recovery.md:13-17` [C]）。
- `96a55e1`（#469 / PR #471）[A]：瞬时 429 原本被报成 `402 quota_exhausted`，客户端视为终态直接放弃 → 改 `503 overloaded`。
- 反向（`internal/proxy/upstream_errors.go:32-36` [C]）：号池真耗尽时刻意**不返回 503**，返回 `402 billing_error` + `x-should-retry: false`，源码原话 `It is deliberately not a 5xx/overloaded error, which clients retry with backoff`。

双向错标都会造成损失：把终态当瞬时 → 退避风暴白烧配额；把瞬时当终态 → 用户看到「直接重试不会恢复」而放弃。

### 当轮复跑

```text
[D] go test ./internal/proxy -run 'TestAgentRetryNoticeStrippedOnClientEchoAndAppendedOnExhaustedError|TestIssue616IncrementalInPlaceRecoveryEvictsDirtyWSAndStripsSuggestions|TestAgentRecoveryTransientCursorPageErrorIsPendingAndNeverResubmits' -count=1
    ok  notion-manager/internal/proxy  1.003s   (exit 0)

[D] python3 -m unittest test_claude_notion.py
    Ran 138 tests in 8.366s   ->  OK   (exit 0)
```

代理层 `internal/proxy/agent_recovery_test.go` 共 **35** 个 Test 函数 [C]，其中 `...NeverResubmits` / `...NoDuplicateSend` / `...NeverFailsTurnOrResubmits` 是直接钉「绝不重复提交」的一组 [C]。

---

## 追问链参考答案

### 1. 方案 B 的失效边界

B 会在「**上游返回提交成功但实际未落库**」的竞态下伤到用户：明明远端没脏，也被判为不可重放，代价是整轮重放全量历史（成本、配额、用户等待）。

本仓的选择是保留这个更轻的失效面。判据写在 `docs/word-tool-recovery.md:102` [C]：只有「未提交上游前取消」才保留绑定。理由是可逆性不对称——重放全量只是变贵，带污染续跑是**状态机已经分叉且无法追溯**。

高级答案应当能补一句：`wasSubmitted()` 的语义边界就是这套方案的上界，一旦上游出现「提交响应与落库异步」的实现，这条判据必须换成显式的幂等键（客户端生成的 `clientMessageID` 去重），而不是靠提交标志位。本仓确实另有 `clientMessageID` 与 thread 绑定，属同一思路的两层。

### 2. 后台自动任务的重试风暴

真实案例（#250 / PR #254，`2fe2549` + `48986a0`，2026-10-19 [A]）：桌面端在主对话进行时后台调 `codex_memories_write::phase1`，硬编码 `model: "gpt-5.6-luna"`，本地不认识该模型 → 连续 **5 次 503** 重试并抢占网关并发槽位；若强行转发上游还会创建一次性垃圾线程，白耗号池 6h 配额 [E]。

处置是**入口 0ms 短路返回空 `response.completed`** [E]，即：无人值守的后台请求不享有交互式退避预算。这类请求的答案是「不该重试」，而不是「退避更久」。

同簇的配套约束还有：原地重答上限保持 **2 次不放大为 4 次**，漏包 JSON 不得触发全量重放风暴（pitfall 条目 67，`docs/pitfalls.md:120`，refs #430 / #434 / #437 [E]）；退避预算在 `170,000B → 120,000B` 收缩时曾把 5xx 变成 `400 too_large`（#213 / PR #214 [E]），后来靠「预算不足自动回退建新线程」收口。

### 3. 换系统的变体

| 系统 | 「提交即不可重放」对应成什么 |
| :--- | :--- |
| 消息队列消费端 | 已执行副作用后不得无幂等键重投；对应 `visible timeout` + 去重表 + 死信，而不是加大 `max_receive` |
| 支付网关 | 商户订单号做幂等键，重复请求返回**原结果**而非重跑；核心是「重放安全靠键，不靠不重放」 |
| RPC at-least-once | 方法级标注 idempotent / non-idempotent，写方法默认不重试（gRPC 的 `retryPolicy` 明确禁止对 `WAIT_FOR_READY` 之外的写做盲目重试） |
| 数据库连接池 / 主从切换 | 事务中途断连必须回滚后由上层**显式重放**，不能由驱动透明重发 |
| 缓存回源 | single-flight + 请求去重，等价于「同一逻辑请求最多一个在途」，本仓 `agentPollMaxInFlight = 3` 只对**只读轮询**做 hedge 就是这个原则 [C] |

最后一条最能体现设计的分寸：**只有只读操作才允许并发 hedge，写操作不进**。`hedgedPoll` 的注释原话是 `runs a read-only fetch ... nothing is ever abandoned without a replacement`（`agent_recovery.go:191-194` [C]）；写侧的「不重发」语义落在错误文案里——`agent_recovery.go:420` 的 `[bridge:pending]` 明写 `网关未重复发送请求，请以相同请求重试以取回回复`，`:417` 的 `[bridge:malformed_tool_call]` 明写 `本次未执行任何本地工具、未重发请求` [C]。

### 4. 宁可丢一次上下文，还是冒带污染续跑十轮

选丢上下文。判据来源是本簇的真实回滚：`e9cc8fe` → `29e96df` 同日撤销，跨度 **0 天** [A]。

之所以能这么快定论，是因为「带污染续跑」的后果**不可观测也不可逆**（用户只会说答案越来越怪），而「重放全量历史」的后果是可量化的成本（字节数、配额、延迟）。工程上应按「失效能否被检测」来选，而不是按「失效看起来严不严重」。

---

## 三档判定

**初级**

- 说出「POST 有副作用，重试要幂等键」。
- 知道重试要限制次数与总时长。
- 缺：说不清这道题里副作用是**由自愈本身**写进去的。

**中级**

- 立刻看出「原地重答 2 次」已经把远端写脏，因此保留绑定是在固化污染。
- 能给出可机检判据（「本轮是否已提交」这一个布尔位），并说清测试要观察 signal 数、连接代次、是否重放全量。
- 知道不可重试标记要显式回给客户端，且错误分类不能错标。

**高级**

- 指出真正难点是**重放资格的判据要从上游提交语义推导**，不是配置开关；能给出「未提交才保留、提交即清理」这条线并解释为什么不做更细。
- 主动追问中间层是否吞掉幂等信号，并给出「不依赖透传」的兜法（响应体同时带一份语义）。
- 能区分「命中率」与「命中到一个已脏状态」这两个不同的成功指标，并指出前者曾是导致误判的元凶。
- 指出后台自动任务不该享受交互式退避预算，这是同一根因的另一个断面。

---

## 扣分点清单

- 把「客户端重试 100% 命中同一会话」当作修复成功，不看命中之后的状态是否正确。
- 用「加锁 / 加去重」这类通用词交差，给不出本链路上可观测的判据字段。
- 让重试安全性依赖中间层是否透传某个头，没有第二份兜底。
- 提出保留绑定并「再加一层校验」——这正是被撤销的 A 方案，属于在报错点叠补丁。
- 把重试过程说明写进返回正文。
- 混淆瞬时与终态：把配额耗尽报成可重试 5xx，或把瞬时 429 报成终态 402。
- 用文档约定「不要重放」代替确定性断言。

---

## 可迁移性一句话

**写操作的资格判据来自「这次尝试是否已产生远端副作用」，而不是「这次尝试是否返回成功」**——任何有状态重放系统（消费端重投、事务补偿、断点续传、支付幂等键）都直接成立。

不可迁移的部分只有粒度：`bindKey` / `convID` / 连接池驱逐是 WebSocket 池实现细节，换系统只需保留「提交即视为污染」这条判据本身。

---

## 本答案的数字来源逐条对账

| 数字 / 结论 | 口径 | 取法 |
| :--- | :--- | :--- |
| 原地重答 2 次、写脏 2 轮、撤销理由原文 | [C] | `grep -n wasSubmitted docs/word-tool-recovery.md` → `:102` |
| `word.go:1224-1225` 终版条件 | [C] | `sed -n '1224,1225p' internal/proxy/word.go` |
| 被撤销写法含 `!meta.retriedInPlace` | [B] | `git show 29e96df` 看单行 diff |
| 204 insertions（#617）／3 files 18+/41−（#619） | [B] | `git show --stat e9cc8fe` / `git show --stat 29e96df` |
| 3 signal、`signalConns 1/1/2`、不重放全量 | [C] | `internal/proxy/word_continuation_test.go:1885` 起 |
| `x-should-retry` 26 处断言 / 6 文件 | [C] | `grep -rn x-should-retry internal/proxy/*_test.go \| wc -l` 与按文件 `-c` 统计 |
| 写入点 `:517` / `:519` | [C] | `sed -n '517p;519p' internal/proxy/agent_recovery.go` |
| agent_recovery_test.go 35 个 Test | [C] | `grep -c "^func Test"` |
| 402 vs 503 双向错标两段源码注释 | [C] | `sed -n '28,38p' internal/proxy/upstream_errors.go` |
| 10-31 → 11-02 → 11-02 三连、回滚间隔 493 秒 | [A] | `git log --grep=616` 取 author date，并用 `--date=raw` 取 Unix 时间戳差（1793609934 − 1793609441） |
| luna 5 次 503、0ms 短路、170000B→120000B、NewAPI 吞头 | [E] | `docs/pitfalls/05-launcher-and-operations.md:17`/`:30`、`docs/agent-thread-recovery.md:67`，本会话未复现 |
| 180 次乘积上界、`proxy_next_upstream_tries` 单 upstream 无效 | 推断，**未实测** | 由 `12×3×5` 与 nginx 指令语义推出，无仓内用例 |
