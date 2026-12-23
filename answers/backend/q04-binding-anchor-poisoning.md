# A04 · 参考答案：身份键、历史锚点与不可信尾巴

配套题目：`questions/backend/q04-binding-anchor-poisoning.md`

来源：真实仓 `notion-code-bridge`，簇笔记 `clusters/session-resume-race.md`

口径标签：`[A]` git log、`[B]` git show、`[C]` 读源码行号、`[D]` 实跑命令、`[E]` 仅 Issue 记录未复测

时间与行号：行号一律以 HEAD `678e919` 为准，日期取 author date（该仓混用 -0700 与 -0400，UTC 归一后逐条不变）

---

## 根因结论

三类现象共用一个错误前提：**把客户端上送的历史当成可信证据**。

具体拆开：

1. 恢复模式会自行补写历史（合成 `assistant` + 合成 `user` 对），使尾段不再满足「纯用户尾」判据，于是落入分叉分支

2. 工具回传轮末条是 `tool`，`setAgentEditableTurn` 直接清空 `edit_prefix_hash` 并返回（修复前，`[E]` Issue #94 现场取证 `edit_prefix_len: 3` 而 hash 为空），锚点缺失导致改稿无法被识别

3. 辅助请求复用同一身份键，抢先把绑定占成一个未完成的单消息线程，主请求于是被当成「上一轮还没跑完」

三者必须一起修，因为它们是同一个判据的三个方向：判据写严则误伤正常改稿（现象 1、2），写宽则放过真实篡改与身份抢占（现象 3）。

真实收口（`[B]` + `gh api` 核实）：

- `d97ad3f`（PR #66 / Issue #59）落 `stripSyntheticResumeMessages`（`agent_edit.go:43-77`）+ 合成常量（`:16-17`）

- `b1e5fa1`（PR #95 / Issue #94）补工具轮锚点分支（`agent_edit.go:95-99`）

- `f17e280`（PR #65 / Issue #61）处理被放弃的标题辅助绑定，4 files, 79 insertions

- `6d399cc`（PR #25 / Issue #25）把 away recap 路由到独立辅助绑定，4 files, 244 insertions

- `1f77b31`（PR #12 / Issue #11）确立身份键优先级，废弃 `tools=0` 猜辅助

---

## 取舍结论（对应题干方案表）

| 方案 | 结论 | 依据 |
| :--- | :--- | :--- |
| A 以「本轮无工具」认定辅助请求 | 不选 | 会把用户改过的会话静默并到一次性线程（Issue #11 审查第 1 轮 P1，`[E]`） |
| B 命中已知文案先剔除 | 部分采用 | 必须剥离，但不能改动原始哈希链。纯文案匹配会随客户端小版本腐化（`[E]`） |
| C 每类可续接轮都留锚点 | 选 | 消除工具轮永久卡死，且不放宽任何篡改判据（`agent_edit.go:95-99`） |
| D 放宽续接判据 | 不选 | 会让真实历史篡改一并过关，被否决记录见簇笔记 3.9 |

合成尾的两条文案常量在 `agent_edit.go:16-17`，剥离函数 `:43-77`，四处调用点 `agent_thread.go:1005,1022,1076` 与 `agent_binding.go:296`（均 `[C]`）。

---

## 三档判定

### 初级

- 认出「尾部多出来的两条不是用户输入」意味着客户端会自造历史

- 提出进上游之前先把合成消息剔掉

- 知道剥离不能改动原始哈希，否则续接判定会连锁失败

达不到：把问题归到「客户端版本不对」或「加个 if 特判这个文案」。

### 中级

- 指出锚点必须**对每一类可续接轮都成立**，工具轮也不例外（`agent_edit.go:95-99`，`[C]`）

- 区分「接管」（无工具单轮绑定被带工具主对话取代，`rebindCandidate`，`agent_binding.go:1106-1108`）与「编辑」（同锚点换尾，`interruptedAgentEdit`，`agent_edit.go:127-144`）

- 指出稳定身份键只能取显式会话 ID：`prompt_cache_key` 与普通 `user_id` 不能冒充终端身份（`[E]` Issue #11 第 2 轮，曾出现两个真实终端被并成一个 thread 的反例）

### 高级

- 指出现有结构判据的两个隐藏维度：附件偏移（`EditAttachStart`，`agent_edit.go:88-92`）与摘要指令排除（`classifySummaryInstruction`，`agent_edit.go:32-34`）

- 能引真实腐化证据说明字面文案匹配的脆弱性：客户端小版本升级改了辅助提示词措辞后再次漏判（`[E]`，pitfalls 第 49 项，2.1.280 → 2.1.303）

- 能说出「宁可报错也不静默新建」的量化收益：同身份键并发 20 次任意顺序仍只有 1 个线程（`[E]` Issue #11 修复说明），代价是辅助请求只能失败

- 主动指出文档口径与真身不符这个陷阱：`docs/pitfalls/03-session-and-recovery.md:12` 写的 `unacceptedHelperSuperseded` 在 Go 源码里 grep 零命中，真身是 `unacceptedTurnSuperseded`（`agent_binding.go:1177`）+ `rebindCandidate`（`:1106`），`[C]`

---

## 追问链参考答案

### 追问 1（文案匹配失效）

- 失效条件：上游客户端改掉合成短句的字面文案，或把它拆成两条以上消息

- 可观测信号：同一会话键的 `diverged` 报错率在客户端版本升级当天跳变，而网关未发版，且 `isSyntheticResumeAssistant` 命中数骤降为 0

- 收敛方向：把「合成消息」判定从文案改为结构（`model` 为合成标记 + 无工具 + 与用户尾相邻成对），并让 `editableReplacementTail` 接受结构对（当前实现混合了两种：`agent_edit.go:24-26` 用文案，`[C]`）

- 该簇里真实发生过两次同类漂移，说明这不假设性风险（`[E]`）

### 追问 2（身份键改由网关注入）

- 现象 3 整类消失：辅助请求无法再复用主会话键抢占绑定，`rebindCandidate` 与「未持锁单消息接管」这两条规则可删

- 现象 1、2 仍在：因为它们来自**历史内容**而不是身份，锚点判据不可替代

- 剩一个必要项：网关注入的键必须能跨进程重启存活（对应本仓 state 文件持久化 + `.tmp`/`Rename` 原子写，`agent_thread_store.go:1060-1064`，`[C]`）

### 追问 3（代价归属）

- 该实现选择：主对话连续性优先，辅助请求明确报错，让客户端自己吞掉失败

- 判分看候选人是否承认代价存在，而不是宣称「都能兼容」

- 加分：指出「一个会话 = 一个上游线程」是可验证不变量（create 计数 ≤1），能被测试锁住，把它写成文档约定算降级

---

## 防线参考答案

双向都要钉住：既防误放行篡改，也防误拒正常改稿。

参考实现的做法是**同文件对称用例**（`[C]`）：

- `TestAgentInterruptedEditThenClaudeResumeSyntheticMessages`（`agent_edit_resume_test.go:602`）→ 合成尾必须被接受

- `TestAgentInterruptedToolResultLegacyEmptyEditPrefixHash`（`:763`）→ 存量空锚点 state 也要能恢复

- `TestAgentEditNeedsDisconnectAndUnchangedPrefix`（`agent_edit_test.go:132`）→ 缺断连证据或前缀变了必须拒

- `TestAgentFirstBuildFromHistoryWithImageRefusesEdit`（`agent_edit_test.go:458`）→ 不可证明的历史图片边界拒绝编辑

- `TestAgentBindingAbandonedHelperDoesNotWedgeMain`（`agent_title_test.go:314`）→ 被放弃的辅助不再 wedge 主会话

- `TestAgentAwayRecapConcurrentMainAndRecap`（`agent_title_test.go:459`）→ 主对话与回顾并发不互相污染绑定

本会话当轮实跑（`[D]`，exit 0）：

```bash
go test ./internal/proxy -run "TestAgentInterrupted|TestAgentEdit|TestAgentThread|TestAgentSeq|TestAgentCloudInterrupted|TestAgentTitle" -count=1
go test -race ./internal/proxy -run "TestAgentInterrupted|TestAgentEdit|TestAgentTitle|TestHedgedPoll" -count=1
```

输出 `ok notion-manager/internal/proxy 4.852s` 与 `ok ... 4.354s`（`-race`），过滤器匹配 57 个测试。7 条具名用例单跑 `-v` → 7 PASS / 0 FAIL，`ok ... 1.474s`，均 exit 0。

---

## 扣分点

- 把客户端上送的历史当可信输入来做续接判定

- 用 `tools=0` 这类结构假设代替证据识别辅助请求（历史上曾因此静默并会话）

- 用放宽校验来消除报错，不说明放宽后哪些真实篡改会被放过

- 只剥合成尾巴，却不保证原始哈希链不被改动

- 混淆「接管」与「编辑」，把两者写成同一个分支

- 只做当日文案匹配，给不出文案腐化时的可观测信号

---

## 可迁移性

成立：「客户端可控输入皆不可信」与「续接判定必须锚在可验证前缀 + 受控尾段」这两条换个系统照样成立，等价于事件溯源里的 snapshot 加版本校验，以及支付回调里金额与订单号重算，共同点是去重键不能来自客户端。

不成立：两条合成短句的字面文案、`stop_reason=interrupted` 字段名、`tools=0` 这类结构假设的具体形态，都属于该客户端版本的实现细节。

规模参考（`[B]`）：本簇 17 个提交、59 个文件、+7,152 / −573，首修 2026-10-12 到终修 2026-10-19 跨 7 个日历天（首末两笔两种归日相同，精确为时间戳差 158 小时，中间 5 笔按 UTC 会跨日）。
