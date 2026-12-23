# A12 · 一条守卫同时产出「误杀」和「漏放」两类相反工单

> 对应题目：`questions/ai-agent/q12-guard-exemption-conflict.md`
> 仓：`/Users/mac/Code/notion-code-bridge`（HEAD `678e919`）；[A]-[F] 口径沿用簇笔记，行号一律 HEAD 口径。

## 标准根因

- 一个谓词承担了两个语义：**「这一轮该不该拦」** 与 **「这一轮的产出能不能交付」**。
- 自愈豁免被写成对**所有**可疑工具生效：`erroredTools[id] && maxAssistantSeq > patch.Entity.Sequence && recoveredOutput`（`internal/proxy/agent_thread.go:398`，[C]）——「报过错 + 后续有产出」等于免责，于是最危险的那一类能力也被一并放走（工单 C）。
- 交付判据只有一级：`hasSubstantiveRecoveredReply`（长文级，`agent_thread.go:343`，[C]）。误调工具后只要正文够长就算「已恢复」，于是模型真正拿到了工具产出、后续回合靠该产出继续干活的场合也被误杀（工单 A）。
- 正文措辞正则被当主力兜底：`cloudSandboxTextLeakPattern`（`agent_thread.go:525`，[C]）匹配文本里的沙箱路径特征，用户合法引用同一段 URL 时必然误伤（工单 B）。
- 重问失败路径退化：原实现把「被拦 → 重问被上游拒」统一塌缩成 `ErrEmptyResponse`，客户端丢掉原因（工单 D）。

对应修复链（[A][B][F]）：`1c10be6`（PR #158，2026-10-16，首次引入守卫）→ `51eb596`（PR #216，2026-10-18，3 files +235/−11，加自愈豁免，开出工单 C）→ `c34c1a4`（PR #290，2026-10-19，8 files +213/−28，加永不豁免名单 + 两级交付判据）→ `13cf1d8`（PR #352 / Issue #351，2026-10-23，6 files +86/−4，重问失败显式回错）。

## 取舍结论（对应题干方案表）

| 方案 | 结论 | 依据 |
| :--- | :--- | :--- |
| A 给守卫加布尔开关 | 不选 | 症状是判定维度混在一层，开关只掩盖；`:398` 那条与判断本身就已经是一次开关化 [C] |
| B 危险度名单永不豁免 | 选 | `isCloudSubagentToolName`（`:361`，1 精确名 + 3 substring [C]）把危险类从自愈豁免里摘出来，工单 A 与工单 C 才能同时成立 |
| C 拦不拦 / 交付不交付拆两级 | 选 | `hasRecoveredPostToolOutput`（`:351`）比 `hasSubstantiveRecoveredReply`（`:343`）多承认「本轮产出合法工具调用」这一级 [C]，两类误杀根因不同不能用一个谓词 |
| D 收紧正文措辞正则 | 只做补充层 | `cloudSandboxTextLeakPattern`（`:525` [C]）仅在一条工具调用都没抓到时兜底，否则必误伤合法引用（工单 B） |
| E 重问失败不退化 | 选 | `13cf1d8`（PR #352 / Issue #351 [B][F]）把「重问被拒」改成带状态与机器码的错误；测试断言 `failed / 502 / ShouldRetry=false` 且禁词不外泄 [D] |
| F 守卫搬去客户端执行前 | 不选 | 交付物已被污染，且拦不住「根本没在本地执行」这一类；判定点就在交付前那一刻（`agent_thread.go:2144` [C]） |

## 关键机制（终版）

- **两级交付判据**：`hasRecoveredPostToolOutput`（`agent_thread.go:351`，[C]）= 「本轮产出了合法工具调用」或「长文级有效」，比原来的单级长文判据更宽，专门治工单 A 与工单 B 里的误伤。
- **危险项永不豁免**：`isCloudSubagentToolName`（`agent_thread.go:361`，1 精确名 + 3 substring，[C]）前置在自愈豁免之前短路，名单内即使报错也不免责。
- **内部工具白名单**：仅 3 个条目（`agent_thread.go:394`，[C]），其余进 `blocked`。
- **措辞正则降为补充层**：只在「一条工具调用都没抓到」时才兜底（`agent_thread.go:351` 取反作为前置条件，[C]）。
- **失败不可退化**：重问被上游拒时保留脱敏状态与机器错误码，`agent_thread.go:2144` 分支返回明确错误而非空回复（[C]）。

## 三档判定

- **初级**：能说出「豁免条件太宽，把危险工具也豁免了」，并给出把危险名单前移的修法。
  典型不足：只解释工单 C，答不出 A 与 B 为什么方向相反。
- **中级**：能识别「一个谓词两种语义」这一结构性问题，拆出「拦不拦」与「交付不交付」两级；能说正文正则天然会误伤合法引用，只能当补充层。
  加分：主动要求成对反向断言。
- **高级**：能把名单腐化写成可观测问题（危险项命中但被判合规 = 反向埋点告警），并给出顺序判断——先修漏放（不可回滚），误杀可先用重问兜住再优化；能指出「重问次数」不是可靠性手段而是成本上限。
  最佳表现：能说出错误码不能退化，否则面板与网关状态不一致会让下一轮排障重新走一遍弯路。

## 追问答案

**1. 名单腐化方式与防线**

- 腐化方式：上游给危险能力改名或新增同类工具（本例名单只有 4 条匹配规则，[C]），新增项默认落回「可被自愈豁免」，静默退回工单 C。
- 防线（推荐）：把名单从上游能力清单**生成**而不是手写常量，并在 CI 里断言「上游声明的宿主工具集合 ⊆ 已知分类表」，出现未分类项即失败；再加一条线上反向埋点「含危险类调用却被交付」计数。
- 兜底：未分类的新工具默认按危险处理（fail closed）。

**2. 换系统的对应反例**

- 关系库：把「语句失败后自动重试」和「DDL/GRANT 权限判定」写在同一个拦截器里——失败重试逻辑一旦放行，危险语句跟着漏。分层：权限判定（按对象危险度，永不因重试放宽）→ 执行重试。
- 消息队列：消费者「重试 N 次后进死信」与「消费者是否有权写某 topic」混判，结果权限被重试策略覆盖。
- RPC 熔断：熔断器把「上游返回 5xx」当成可跳过鉴权的理由；正确做法是鉴权在熔断之前，且不可被降级。
- 共性：任何「失败自愈」路径都不得跨越「授权/危险度」判定层。

**3. 修的顺序**

- 先修漏放（工单 C）：漏放的后果是远端真的执行了动作、本机数据出境，不可回滚；误杀的后果是一轮延迟，可被重问兜住。
- 再修误杀（工单 A / B）：此时已有永不豁免名单兜底，放宽交付判据不会重新打开安全口子。
- 顺序反了的代价：先放宽交付判据 → 安全口子立刻重开（本仓真实踩过：`51eb596` 到 `c34c1a4` 相隔 1 天，按 author date 记录时区归日 [A]）。
- 工单 D 与二者正交，可并行修，但必须先修——否则漏放的证据不可见。

## 实跑凭据（[D] 当轮 exit 0）

- `go test ./internal/proxy/ -run 'TestIssue289CloudSubagentAndBlockedToolsAllBranches' -count=1 -v` → PASS，4 subtest 名称逐字对应工单 A / C / B：
  `intercepts_notion_spawn_session_and_cloud_bash_even_when_turn_ends_with_local_JSON_tool_call`、`intercepts_notion_spawn_session_even_when_tooled_is_false`、`errored_notion_spawn_session_is_never_excused_by_self-recovery`、`local_JSON_tool_call_mentioning_session-file_in_arguments_without_native_tool_is_not_falsely_blocked`。
- `go test ./internal/proxy/ -run 'TestAgentBlockedToolContinuation' -count=1` → `ok 0.516s`（治工单 D）。
- `go test ./internal/proxy/ -run 'TestAgentBlockedNotionWorkspaceToolOrSandboxInterceptedInPlace' -count=1 -v` → PASS，含纯文本沙箱拒答子用例。

## 扣分点

- 用新布尔开关区分渠道/模型来「临时放行」，把三层语义压成更多分支。
- 认为工单 A 与工单 C 是同一个 bug 的两种表现，只做单向收紧。
- 把交付判据放宽成「有文本就算恢复」，于是工单 B 与污染交付同时回归。
- 重问失败仍然返回空回复，或把上游原始错误体直接透给客户端（品牌与内部细节外泄）。
- 只跑正向测试就宣称修完；缺少反向断言时，下一轮豁免补丁必然踩坏拦得住那条。

## 可迁移性

- 一句话：凡「安全/权限判定」与「失败自愈/降级判定」共用一个谓词的系统，迟早同时出现误杀与漏放——拆成「危险度名单（不可被降级绕过）」+「交付质量判据（可分级放宽）」两层，并给每层各配成对断言。
- 变体举例：网关鉴权 vs 重试熔断、DB 授权 vs 语句自愈、Agent 工具白名单 vs 回合恢复、缓存降级 vs 数据出境合规。
