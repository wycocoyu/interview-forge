# A09 · 参考答案：出站改写链的三段式与顺序

- 对应题目：`questions/ai-infra/q09-outbound-identity-rewrite-pipeline.md`
- 来源簇：`clusters/identity-scrubbing.md`（Issue #595 #630 ｜ PR #597 #599 #600 #601 #602 #603 #605 #631）
- 取数口径：[A] `git log` · [B] `git show --stat` / `gh pr view` · [C] 读源文件（grep/wc/解析） · [D] 当轮实跑测试 · [E] 仅仓内文档/Issue 记录，未复测
- 通用口径：行号一律以 HEAD `678e919` 为准；字节数按 Go 字面量转义解码后计（`\n` 记 1 字节）；日期按提交自身 author 偏移归日

## 真实根因（三因叠加，缺一不可解释现象）

**根因 1 · 三套身份叙事在同一个单字符串里对撞，触发了上游反伪装防线** [E→C]

网关把 `system + messages + tools + tool_choice` 整体序列化成一个 JSON 串投给上游
（`internal/proxy/m365.go:163` `m365PromptRoles`，挂点 `:208-211`）。
客户端注入的 `You are Codex, based on GPT-6 Astra …`、`<app-context># Codex desktop context`、
`You are '/root', the primary agent` 原样进了这个串。
上游 `AppContext.app = "Word"` 一侧有自己的内置叙事，收到「你在 Codex 桌面端里」这种声明时
走的是宿主反伪装：回退自称「目前在 Microsoft Word 中协助你」，并断言
「你提供的 Codex 客户端上下文与我当前所在的应用不同」。

即：**泄漏不是模型随机幻觉，是两套系统提示词互相否证后的产物。**

**根因 2 · 第 1 轮的泄漏文本被写进会话态，第 2、3 轮不是新故障而是回灌** [E→C]

日志三条都是 `attempt=1 buffered=true outcome=complete error_code=none`，
`prompt_bytes = 135203 / 9464 / 9190`，第 2、3 轮 `continuation_hit=true`。
增量续接把落盘的 `AssistantOutput`（`.word_threads.state`）直接当历史再发上游，
所以「修好了本轮」并不等于「修好了下一轮」。

这条决定了方案形状：清洗必须做**三段**，只做出站本轮不够。
本簇第 5 刀 `4519d3f`（PR #602，+74 -11）专门补历史段
`sanitizeWordAssistantHistoryText`（`internal/proxy/m365.go:2104`），
由 `sanitizeWordMessages`（`:2115`）对 assistant 角色生效。

**根因 3 · 「你在问身份」这个窄触发门，挡不住模型主动推诿** [C→D]

`sanitizeWordAssistantText`（`m365.go:2013`）早期只在识别到身份/能力问句时介入；
`#630` 的语料是模型**主动**自称云端助手、主动把 `tool_calls` 推回用户，没有问句可匹配。
第 7 刀 `d3ca642`（PR #605，+217 -52）把触发门从「用户问身份」扩展到
「回复文本自身含宿主痕迹」，并按有无 `tool_calls` 分两路：
无工具走 `sanitizeWordAssistantText`，有工具走 `scrubWordHostPersonaLeaks`（`m365.go:1922`）。

## 终版方案要点

四段流水线，顺序即语义 [C]：

1. **入站中性化**：`sanitizeWordSystem`（`m365.go:2202`）→ `replaceWordStockSystemIdentity`（`:1574`）
   连做 7 步（模型身份正则 → 32 对 `wordIdentityReplacer` → 18 对 `wordDispatchLabelReplacer` →
   重复中性身份去重 → 剥 `<oai-mem-citation>` / 尾随 `<suggestions>` → 删反规避指南常量 → 5 对品牌词替换）。
   注意：**只改线缆副本，不改 `req.Messages` 原地切片**——否则摘要哈希与续接判定被污染。
2. **出站形状优先**：`unfenceEnvelope`（`m365.go:981`）先脱围栏，
   **只在 `!json.Valid` 时**才剥块并调 `unescapeWordMarkdownJSON`（`:1014`）还原单反斜杠 `\_ \[ \] \*`，
   同时保留合法 `\\_`。形状问题与身份问题在此分家。
3. **出站文本归一**：`hasCodeFence` 粗闸（`m365.go:2020`）+ 围栏外分段重写
   `transformOutsideCodeFences`（`internal/proxy/agent_thread.go:742`，按行扫 ``` 与 ~~~，
   围栏内整段原样回写）；兜底 `wordScrubbedReplyIsVacant`（`m365.go:2002`）判空后整段替换。
4. **历史与续接同步**：`word_continuation.go:270 / :281 / :666` 三处挂清洗，
   保证摘要与比对切片用洗后文本。

## 参考方案与取舍（题干五选项的结论）

| 方案 | 结论 | 依据 |
| :--- | :--- | :--- |
| A 只改请求侧 | **不够** | 上游自带叙事不受网关控制；且第 1 轮泄漏已落盘，第 2、3 轮 `continuation_hit=true` 会把脏历史再发上游，形成自我回灌 |
| B 只改响应侧 | **不够** | 落盘历史没洗，续接摘要与历史比对切片仍带脏文本 |
| C 请求侧 + 响应侧 + 会话态三处都改 | **选它** | 三处缺一即回灌；本簇真实收口即此形态（PR #602 专门补会话态段） |
| D 洗成正向身份说明后返回 `end_turn` | **禁** | 把失败洗成成功，掩盖上游策略拒绍；本簇明确删了这条分支 |
| E 加意图分类器 | **未采用** | 只做确定性签名匹配，误判不可回归 |

## 防线落点（簇内实测）

- **形状先于清洗**：`unfenceEnvelope`（`m365.go:981`）先脱围栏，**只在 `!json.Valid` 时**才动内容
- **围栏粗闸**：`hasCodeFence`（`m365.go:2020`）；细粒度靠 `transformOutsideCodeFences`（`agent_thread.go:742`）
- **判空兜底**：`wordScrubbedReplyIsVacant`（`m365.go:2002`），CJK 按 rune < 4 / 英文按词 < 3
- **精确率与召回率双约束夹具**：`word_prompt_test.go:925-931`
- **埋点不落正文**：`logUpstreamFailure`（`m365.go:2239`）只记 code / status / size / shape

## 追问 1 答案（围栏短路的失效场景与分段重写代价）

**会漏的场景**：真实代码任务里「带围栏的解释 + 一句宿主自称」混排。
`hasCodeFence` 只要看到 ``` 或 ~~~ 就跳过 `sanitizeWordAssistantText` 的**前三条**整段重写分支
（`:2024 / :2033 / :2052`），那句宿主自称就漏网了（除非它同时命中 `:2080` 的标记词链，
那条不带 `!hasCodeFence`，但走的是删除而非重写）。

**分段重写的代价**：`transformOutsideCodeFences` 只做**句子级删除**，
做不了「整段替换为正向身份陈述」这种重写——因为重写需要整段语义上下文。
所以真实做法是两层并存：粗闸保住「绝不破坏代码块」这条硬约束，
细粒度交给分段函数处理可局部删除的条目。
代价是覆盖率下降 + 一条按行扫描的解析器要维护围栏配对（`fenceMarker` 未闭合时剩余整段原样输出）。

**加分回答**：指出簇内实测的精确率/召回率双约束夹具
（`word_prompt_test.go:925-931`：围栏外「支持导入 Word 文档（.docx）」必须保留、
「编辑当前 Word 文档」必须删、围栏内 Go 结构体必须逐字保留）。

## 追问 2 答案（换系统是否成立）

**成立，且与「上游是谁」无关。** 三段式等价于任何带状态代理都躲不开的问题：

- 消息队列消费端清洗：入站 = 生产端 header 归一，出站 = 本条消息脱敏，
  历史回写 = 死信队列 / event-sourcing 归档里**已落盘的脏事件**不回洗就会在重放时二次扩散
- RPC 网关：入站 = 上游元数据中性化（别把内部服务名带到外部响应），
  出站 = 本跳改写，历史段 = 链路追踪 / 审计库里的上一跳 span
- 关系库审计视图：三段退化为两段（无历史回灌），
  因为读侧视图每次重新计算——**这恰好说明历史段存在的必要条件是「响应被缓存或被复用为下一轮输入」**

不变的那条：**只要代理层把输出写回一个会被再次当作输入的状态（缓存、会话态、事件日志），
出站清洗就必须配一个历史清洗，否则修复只在第一轮生效。**

## 追问 3 答案（续接命中率 vs 正确性的判据）

给判据而不是「看情况」：

- **默认洗历史**。理由是本簇的可观测代价不对称：脏历史的代价是**故障自我复制且日志全绿**
  （`outcome=complete error_code=none`，没有任何错误码暴露它），
  而洗历史的代价是续接命中率下降——**这是可测的**（`continuation_hit` 有埋点）。
- **量化阈值**：先看 `continuation_hit=false` 时的额外成本。本簇现场里
  全量重发的 `prompt_bytes` 是 `135203`，增量轮是 `9464 / 9190`——
  差 **14.7 倍**（三个 `prompt_bytes` 现场值取自 Issue #595 正文 [E]，非本会话复现）。所以正确姿势是「洗，但把洗成什么样设计成哈希稳定」：
  历史段用一个**独立的窄归一函数**（只替换合成身份句式，不做句子删除），
  而不是复用出站那个多分支重写函数。
  这正是 PR #602 新开 `sanitizeWordAssistantHistoryText` 而不是复用 `sanitizeWordAssistantText` 的原因 [C]。
- **扣分回答**：说「两个都要，加开关」。没有判据，且开关本身会让续接缓存出现双份状态。

## 当轮实跑证据

命令与环境 [D]：

- `go version go1.26.5 darwin/arm64`，素材仓 HEAD `678e919`（工作树未改动，`git status` 干净）
- `go test ./internal/proxy -run "TestIssue595|TestIssue630|TestWordToolRecovery" -count=1 -v`
  → **`exit 0`**，`ok notion-manager/internal/proxy 1.772s`，**41 个顶层 `--- PASS` / 0 FAIL**
- 本簇回归用例构成：`TestIssue595*` 1 + `TestIssue630*` 29 + `TestWordToolRecovery*` 11 [C]
- 历史成本对比（来自 Issue #595 埋点，[E] 未本会话复现）：全量重发 `135203` vs 增量轮 `9464 / 9190`，差 **14.7 倍**

## 三档判定

| 档 | 答到什么程度算过 |
| :--- | :--- |
| 初级 | 认出泄漏来自「客户端提示词 + 上游自带叙事」对撞，知道要在网关侧清洗，且不能碰代码块 |
| 中级 | 主动指出**历史回灌**（用 `continuation_hit=true` 与 `error_code=none` 推出来）， 答出三段式；知道形状门禁要在清洗之前 |
| 高级 | 指出改写链是**有序副作用链**（PR #603 那 4 行就是证据），并说明历史段必须与出站段用不同函数以免打断续接缓存；给出可测判据（如 14.7 倍 prompt 成本，数据源已标 [E]） |

## 扣分点

- 把三轮泄漏当三个独立 bug，看不出因果链
- 只答「提示词没写好」，不提上游自带叙事不可控这一前提
- 提出「洗成正向身份说明后返回成功」（= 本簇明确删除的假成功分支）
- 防线只有 code review 或文档约定，无确定性断言、无 `shape` 埋点
- 「历史也洗一下」说得轻巧，答不出它对摘要哈希与续接命中的副作用

## 可迁移性一句话

**任何「输出会被重新当作输入」的代理层**（事件溯源重放、带对话缓存的网关、
消息总线的 DLQ 重投、CDC 回灌的数仓）都成立：清洗必须覆盖「本轮」与「已落盘历史」两处，
且历史侧的清洗函数要比出站侧更窄，以免破坏依赖文本稳定性的哈希与命中。
