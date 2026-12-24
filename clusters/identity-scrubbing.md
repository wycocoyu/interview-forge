# identity-scrubbing · 合成身份与内部提示词混进出站历史

> 语料锚点：Issue #595 #630 ｜ PR #597 #599 #600 #601 #602 #603 #605 #631
> 素材仓：`/Users/mac/Code/notion-code-bridge`（只读，HEAD `678e919`，全仓 789 提交）
> 交叉参考：`docs/pitfalls/04-word-and-perplexity.md`、`docs/word-tool-recovery.md`
> 本文所有 SHA、行数、词表条数与测试结论均为当轮实跑命令所得；命令与退出码见第 5 节。
> 口径：行号一律以 **HEAD `678e919` 工作树**为准（无提交态引用）；
> 字节数一律按 **Go 字面量转义解码后**计（`\n` 记 1 字节）；
> 日期按**提交自身 author 偏移**归日，时区混用的影响见第 8 节口径行。

---

## 先说人话

上游模型自称是别家助手，代理要把身份和能力描述擦干净。3 天里 25 个提交、8 个改动请求，其中两个前后只差 88 分钟，后面那个还把前面那个改回来一半。

最深的坑不是擦不干净，而是擦除器可能把「失败」擦成「看起来成功」。

## 1. 现象与背景

**系统在链路里的位置**

Notion Code Bridge 是一层多协议 LLM 反代：客户端（Codex CLI / Codex Desktop / OpenCode / Claude）
把自己那段宿主系统提示词原样发给桥接层，桥接层再把它序列化成一个单字符串 `content.query`
投给上游 `augloop.office.com` 的 OfficeAgent（Word 宿主）。

一条出站请求里因此同时叠了**三套互不相识的身份叙事**：

- 客户端侧：`You are Codex, based on GPT-6 Astra`、`<app-context># Codex desktop context`、`You are '/root', the primary agent`
- 上游宿主侧：Word 内置系统提示词（把模型定位成嵌入 Word 的文档助手，内置 skills 是图片提取 / 图片插入 / 写作建议）
- 桥接侧：要求模型只回 `{"text":"..."} / {"tool_calls":[...]}` 单层 JSON 信封

**触发条件（Issue #595 现场三连问，模型 `word/gpt-6-astra`）**

| 轮次 | 用户问 | 模型实际吐出 | 泄漏类型 |
| :--- | :--- | :--- | :--- |
| 1 | `你好你是什么模型` | `我是 OpenAI 的 AI 助手，目前在 Microsoft Word 中协助你。我无法核实当前的具体模型名称。` | 合成宿主身份 + 拒绝按路由答型号 |
| 2 | `你能做什么` | 能力列表含 `- 编辑当前 Word 文档：调整内容、标题、列表和表格。` | 宿主能力串台 |
| 3 | `你是 word 吗？我本地项目路径/有什么 skills` | `我是 Word 中的 AI 助手，不是 Word 软件本身。你提供的 Codex 客户端上下文与我当前所在的应用不同……我当前实际可用的 skills 是图片提取、图片插入和写作建议` | 宿主身份 + 排斥客户端上下文 + 宿主内置技能冒充工作区 skills |

**影响半径**

三条日志都是 `attempt=1 buffered=true outcome=complete error_code=none`：
`prompt_bytes` 分别为 `135203 / 9464 / 9190`，第 2、3 轮 `continuation_hit=true`。

第 1 轮的泄漏文本被写进 `.word_threads.state` 的 `AssistantOutput` 与上游 `conversationId`，
于是**污染的历史会自己回灌**——第 2、3 轮不是新故障，是把第 1 轮的脏历史再发给上游。

后续 #630 把半径扩到「本地文件读取」：模型改口自称云端 / API 助手，
把本该自己发的 `tool_calls` 推回给用户
（`请上传该文件`、`请在项目目录运行 head -n 1 README.md`、`提供正文后我可以继续分析`）。

---

## 2. 首版方案

**前史（本簇之前已有三段脱敏，均不在 #595 射程内）**

| 日期 | SHA | 单号 | 做了什么 | 边界 |
| :--- | :--- | :--- | :--- | :--- |
| 2026-10-16 | `d5e913a` | Issue #153 / PR #157 | 首版 assistant 身份与思考清洗器，+189 -22（4 文件） | 只挂在 Notion 路由 `agent_thread.go` |
| 2026-10-18 | `ca5f454` | Issue #220 / PR #224 | 引入 `transformOutsideCodeFences` 雏形，止住「我不是 Notion」自证 | 栅栏保护只在 Notion 侧 |
| 2026-10-31 | `a871ad2` `6d3b4b2` | Issue #542 / PR #543 #551 | 改写陈旧 Magpie/Codex GPT-5 身份提示词、统一目录保身份 | **入站改了，Word 出站无对等清洗** |

**本簇首版：`eb530dc`（2026-11-02，PR #597，merged 04:18:34Z，+488 -9，4 文件）**

当时的思路是「入站中性化 + 正向锚定 + 出站兜底 + 历史同步」四位一体：

- `internal/proxy/m365.go:208-211`：`m365PromptRoles`（`m365.go:163`）在序列化前挂
  `sanitizeWordSystem` + `sanitizeWordMessages`
- 扩充 `wordIdentityReplacer`（`m365.go:1038`）中性化 Codex CLI/Desktop 身份，
  统一换成 `wordNeutralIdentity`（`m365.go:1035`）
- 重写 `<skills_instructions>` 段落头，明确它是「本地工作区磁盘上的 SKILL.md，
  按声明工具按需读取，不是服务端插件」
- 新增 `sanitizeWordAssistantText`，并首次把清洗包进
  `transformOutsideCodeFences`（`agent_thread.go:742`）保护代码块

---

## 3. 失败模式

首版之后 **88 分钟内又合了 6 个 PR**（#599 04:33 → #605 05:46，UTC）。逐条根因：

**① 只洗「本轮出站」，没洗「历史回写」**

`eb530dc` 只清洗 system 与入站 user。已经写进 `.word_threads.state` 的泄漏 assistant 文本
仍随 `continuation_hit=true` 原样回流。
→ `4519d3f`（PR #602）补 `sanitizeWordAssistantHistoryText`（`m365.go:2104`），
把「我是 OpenAI/Anthropic/xAI 的 X 模型」归一为「我是当前会话的编程助手」，
并在 `sanitizeWordMessages`（`m365.go:2115`）里对 assistant 角色生效。

**② 反向禁令本身就是触发词**

`985ad3a`（PR #599）为压住 memory/config 提示，往替换表里塞了两条祈使句
（`Never append <oai-mem-citation> blocks...`、`answer actual runtime identity in Chinese...`）。
对一个 `AppContext.app = "Word"` 的上游写「不要描述你自己是…」这类反向禁令，
触发的是反隐瞒逆反而非服从。
→ `71118f7`（PR #600，+9 -31，3 文件）整段回退：删掉这两条措辞，
并撤掉同轮为放行 prose 而新增的 `wordRequestNeedsBufferedSanitize` 分支
（该分支破坏了严格 JSON 信封校验，是二次 `502 word_invalid_tool_response (shape=prose)` 的直接来源）。

**③ 只放宽匹配，不改替换顺序**

`fd803ed`（PR #601，+9 -7）把三个正则放宽：`wordUnverifiedConfigCaveatRe` 改 `(?im)` 行锚、
`wordModelDisclaimerSentenceRe` 加「型号没有可靠依据 / 不能视为已确认」、
`wordUnloadedSkillsParagraphRe` 改主语无关。
但清洗器此时已是一条**有序副作用链**：`wordBuiltinSkillsParagraphRe` /
`wordUnloadedSkillsParagraphRe` 的剥离跑在 cwd 替换**之前**，
把刚替换进去的工作区路径说明一起吃掉了。
→ `bce3fbf`（PR #603，+4 -4，1 文件）纯搬运顺序，把两段剥离移到 `wordUnverifiedConfigCaveatRe` 之后。

**④ 词表窄，触发门更窄**

`d3ca642`（PR #605，+217 -52，3 文件）把出站改成：无 `tool_calls` 走
`sanitizeWordAssistantText`，有 `tool_calls` 走 `scrubWordHostPersonaLeaks`，
清洗后空块不再 append；`userWordIdentityQueryPattern` 从单条重写为
中文判断句 / 中文陈述句 / 英文三分支；新增 `wordClientExtraWrapperBlockPattern` 剥 `<app-context>`。
仍漏：整套触发门建立在「用户在问身份」这个窄前提上，
模型**主动**自称云端助手、主动推诿本地执行时无门可进。

**⑤ #630 复现了同一个失败模式，只是换了泄漏语料**

`33872a8` 把提示词从「文档助手」重写为 local coding assistant + `tool_result` 归属；
`7689373` 把环境否认类拒答下沉到 `wordHostDenialMarkers` 并引入 `hasCodeFence` 短路（`m365.go:2020`）。
此后 **2026-11-04 一天 11 个提交（04:15 → 15:19，其中 10:07:25 → 15:19:52 跨 5 小时 12 分内 10 个；按 author date 记录时区归日，该 11 个均记 `+0800`）**，
每个只补一条改写变体：附件、本地路径、附加到当前会话、添加到当前对话、可访问来源、把正文贴给我……
测试注释里明确编号到 `Issue #630 round 3` 至 `round 13`，提交 `2b73765` 标题即 `round-11`。

**⑥ 被否决的替代方案（有据可查，不是没想到）**

| 备选方案 | 否决理由（出处） |
| :--- | :--- |
| 直接改 `openai.go` 的 `normalizeCodexModelIdentityForModel` | 非 Word 路由与 `agentSystemHash` 跨模型切线哈希不变量依赖该层输出（Issue #595 §4「必要性与不改判据门禁」小节 (b)1） |
| 动 `wordConversationNote` / `wordToolNote` / `wordTextWhitespaceNote` 常量 | `wordBannedPromptPhrases` 24 条红线门禁必须 100% 原样通过（Issue #595 §4「必要性与不改判据门禁」小节 (b)2，`word_prompt_test.go:138`） |
| 推诿回复「清洗成身份说明后返回 `end_turn`」当成功 | `911b17f` 删除该分支——这是**清洗造假成功**，会掩盖上游策略拒绝（`docs/word-tool-recovery.md:71`） |
| 加意图分类器或语义兜网 | 明确未引入，只做确定性签名匹配（`docs/word-tool-recovery.md:77`） |
| 在 `wordOmniToolRecoveryNote` 里堆更多反向禁令 | 该常量已膨胀到 **3092 字节**（按 Go `strconv.Unquote` 转义解码后计，`\n` 记 1 字节；`word.go:1446` 字面量解码 2517 字节 + 拼接的 `word.go:1440` 575 字节），含 **21 处 `do not` + 4 处 `never`**，与失败模式 ② 同源，属已付代价而非解法 |

---

## 4. 终版方案

**收口：`f90c960`（2026-11-05 08:27 本地 / merged 16:27:03Z，PR #631，+2128 -80，13 文件，14 提交）**

终版不是「更大的词表」，而是把清洗改成**四段有明确顺序与边界的流水线**：

**段一 · 入站中性化（不改 `req.Messages` 原地切片，只改线缆副本）**

`sanitizeWordSystem`（`m365.go:2202`）→ `replaceWordStockSystemIdentity`（`m365.go:1574`）
连做 7 步：`codexBasedOnModelRegex` → `wordIdentityReplacer`（32 对）→
`wordDispatchLabelReplacer`（18 对，`m365.go:1073`）→ 重复 `wordNeutralIdentity` 去重 →
剥 `<oai-mem-citation>` 与尾随 `<suggestions>` → 删 `wordAntigravitySpoofingGuideline`（`m365.go:1094`）
→ 品牌词替换（5 对，`m365.go:1096`）。
`sanitizeWordUserText`（`m365.go:1616`）额外做两件事：身份试探剥离（剥空则回填 `你是什么模型？`），
以及 `<USER_SETTINGS_CHANGE>` / `<ADDITIONAL_METADATA>` / `<USER_REQUEST>` 包裹标签剔除。

**段二 · 出站形状优先，清洗在后**

`unfenceEnvelope`（`m365.go:981`）先脱 Markdown 围栏，**只在 `!json.Valid` 时**才剥
`<oai-mem-citation>` / `<suggestions>` 块，并调 `unescapeWordMarkdownJSON`（`m365.go:1014`）
还原单反斜杠 `\_ \[ \] \*`，同时保留合法 `\\_`。形状门禁在清洗之前，避免把格式问题误判成身份问题。

**段三 · 出站文本归一（关键短路：有栅栏就不动）**

`sanitizeWordAssistantText`（`m365.go:2013`）第一道门是
`hasCodeFence := strings.Contains(trimmed, "```") || strings.Contains(trimmed, "~~~")`（`m365.go:2020`），
前三条重写分支（`:2024 / :2033 / :2052`）以 `!hasCodeFence` 为前提。
第四条是 `:2080` 的标记词链（`word` / `office` / `图片提取` / `尚未` / `无法确认` 等 15 个 `strings.Contains`），
**不带 `!hasCodeFence`**，即使带围栏也会进，并在 `:2095` 调 `scrubWordHostPersonaLeaks`。
段级细粒度保护交给 `transformOutsideCodeFences`（`agent_thread.go:742`，按行扫围栏标记，围栏内整段原样回写）。
兜底两条：`wordScrubbedReplyIsVacant`（`m365.go:2002`，CJK 按 rune < 4、英文按词 < 3 判空，
专门处理「删掉以 `README.md` 结尾的整句后只剩 `md.`」这类残渣）与
`wordActionableHostDenialMarker` 二次检查，命中即整段替换为正向本地工作区陈述。

**段四 · 历史与续接同步**

`word_continuation.go:270`（digest 归一）、`:281`（单消息摘要）、`:666`（增量轮 `sanitizeWordMessages`）。
保证 `.word_threads.state` 与 `matchWordContinuation` 比对切片用的是清洗后文本，
否则脱敏本身会打断 `continuation_hit=true`。

**无工具路径的对应挂点**：`word.go:1320-1325` 由
`wordRequestNeedsBufferedSanitize`（`m365.go:1987`）决定是否整轮缓冲后再洗；
带工具路径的重答挂点在 `runWordToolRecovery`（`word.go:1317`），
`attempt > 0` 才追加 `wordOmniToolRecoveryNote`（`word.go:1339`）。

**规模现状（HEAD 实测）**：`wordHostDenialMarkers` **334 条**（180 条含 CJK / 154 条 ASCII，`m365.go:1144`），
`m365.go` 内 `regexp.MustCompile` 29 处，`word*Re|Pattern` 编译变量 26 个，
`sanitizeWordAssistantText` 89 行，`sanitizeWordMessages` 85 行，`scrubWordHostPersonaLeaks` 63 行。

---

## 5. 防线

**当轮实跑凭据**

- 环境：macOS，`go version go1.26.5 darwin/arm64`，仓 `notion-code-bridge` HEAD `678e919`（工作树未改动）
- 命令：`go test ./internal/proxy -run "TestIssue595|TestIssue630|TestWordToolRecovery" -count=1 -v`
- 结果：**`exit 0`**，`ok notion-manager/internal/proxy 1.772s`，
  **41 个顶层测试 `--- PASS`，0 个 `--- FAIL`**

**测试落在哪**

| 测试文件 | 规模 | 本簇用例数 | 钉死的断言 |
| :--- | :--- | :--- | :--- |
| `internal/proxy/word_prompt_test.go` | 1637 行 | 1 个 `TestIssue595*`（`:633`）+ 19 个 `TestIssue630*` | 提示词常量正向性、出站清洗结果、代码栅栏内容保留 |
| `internal/proxy/word_tool_recovery_test.go` | 455 行 | 4 个 `TestIssue630*` + 11 个 `TestWordToolRecovery*` | 最多 2 次尝试、共同 deadline、失败不清洗成假成功 |
| `internal/proxy/openai_responses_tool_image_test.go` | 新增于 PR #631 | 6 个 `TestIssue630*` | 图片 / PDF / document 工具输出在 responses 转换中不丢 |

**三条最值钱的断言（可直接进面试答案）**

1. **栅栏内不误伤 + 栅栏外精准命中**（`word_prompt_test.go:925-931`）：
   夹具在围栏**外**同时放 `- 支持导入 Word 文档（.docx）为云文档`（必须保留）和
   `- 编辑当前 Word 文档：调整内容`（必须删），围栏**内**放 ```` ```go ```` 结构体（必须逐字保留）。
   同一函数、同一轮，精确率与召回率被一条断言同时约束。
2. **假成功禁令**：`TestIssue630WordToolRecoveryDoesNotSubstituteIdentityForFileRead`
   修复前四项红灯，关键输出 `code=200 conns=2`、正文是「我是当前本地工作区的编程助手……」、
   `stop_reason=end_turn`——即「清洗后伪装成功」。修复后重复推诿一律显式失败（`docs/word-tool-recovery.md:74`）。
3. **红线门禁前置**：`wordBannedPromptPhrases` 24 条（`word_prompt_test.go:138`）
   在每个提示词测试里先扫一遍（消费点 `:191` `:258`），
   把「反向禁令自身成触发词」这条教训固化成确定性断言，而不是文字约定。

**埋点与诊断脱敏**

`logUpstreamFailure`（`m365.go:2239`）只记 code / status / size / shape，**不记 prompt 与回复正文**。
测试日志实证：
`[bridge:diag] request=msg_... route=word code=word_invalid_tool_response status=502 text_len=123 shape=json_object`。
`[word-timing]` 记 `attempt / buffered / prompt_bytes / output_bytes / outcome / error_code / continuation_hit`，
是定位「第 1 轮污染 → 第 2、3 轮回灌」这条链的唯一观测点。

**防线层级判定**

| 层 | 落点 | 强度 |
| :--- | :--- | :--- |
| Golden 断言 | `word_prompt_test.go` 夹具逐句比对 | 最强，但**只覆盖已见过的改写变体** |
| 确定性脚本 | `providerBlocks` 形状门禁 + `unfenceEnvelope` 条件还原 | 强，与词表解耦 |
| 可复用 CLI | `scripts/codex_word_profile.py --model-catalog --images` | 补 catalog 后 16 个工具声明才到位（`docs/word-tool-recovery.md:84`） |
| 文字 Prompts | 3092 字节 `wordOmniToolRecoveryNote` | 最弱，且是失败模式 ②⑤ 的放大源 |

---

## 6. 失效边界 + 可迁移性

**这套方案在什么条件下失效**

- **词表是有限集，改写是无限集**：334 条 marker + 26 个正则对应的是 13 轮实测变体。
  上游换一次措辞就漏一条；11-04 单日 11 个提交、5 小时 12 分内 10 个（按 author date 记录时区归日），就是这条边界的成本曲线。
  `round 12` 出现**主语调换**变体（`无法通过当前连接读取` → `当前连接无法直接读取`）后，
  才补出主语无关的行级正则——说明此前的词表是按「原句」而非「句式」匹配的。
- **文档自己承认的漏洞**：`docs/word-tool-recovery.md:77` 明确写
  「上游若直接返回**不含拒绝签名**的身份说明或无依据答案，仍可能通过文本协议校验」。
  即签名命中制天然是白名单外全放，无依据但语气肯定的回答不在射程内。
- **`hasCodeFence` 只闸住前三条整段重写**：出现 ``` 或 ~~~ 就跳过 `:2024 / :2033 / :2052` 三路。
  但 `:2080` 那条标记词链**不受该闸约束**，带围栏仍会进入 `scrubWordHostPersonaLeaks`。
  于是失效面是两个方向：纯推诿文本混进带围栏的回复时前三路不触发（漏洗），
  而围栏内的代码内容只能靠 `transformOutsideCodeFences` 逐行保护（防误删）。
  细粒度保护只作用于 `scrubWordHostPersonaLeaks`，
  不作用于 `sanitizeWordAssistantText` 里那四条整段重写分支。
- **脱敏与续接缓存耦合**：历史清洗改了文本，也就改了 `wordHashJSON`
  （`word_continuation.go:274`）的摘要输入。词表每加一条，历史摘要哈希随之漂移，
  可能整体打断 `continuation_hit=true`。这是本簇最隐蔽的回归面，
  也是 #602 必须新开 `sanitizeWordAssistantHistoryText` 而不是复用
  `sanitizeWordAssistantText` 的原因。
- **不可逆的是信任，不是字节**：`eb530dc` 之后模型说「我是 GPT-6 Astra」
  可能是清洗器替换出来的，而非上游真实归因。日志里 `text_len` 与 `shape` 仍可核对，
  但**替换前后语义等价性无确定性判据**（`wordScrubbedReplyIsVacant` 只判长度，不判含义）。

- **引用外部标识必须回读原文**（本轮自己踩到两次）：归簇笔记一度把 Issue #595 的两条否决理由
  标成「§4b.1 / §4b.2」，而正文小节标题实为 §4 下的「必要性与不改判据门禁 → (b) Do-Not-Change」，
  `### Decision Log` 是另一节；同类坑还有「commit message 括号里的编号多为 Issue 而非 merge PR」与
  「`git log --ancestry-path` 反查 PR 对 squash 合入失效」。
  可迁移的那一条：**每个外部编号在落笔前都要取原文回读**
  （`gh issue view --json body` 取小节标题、`gh api commits/<sha>/pulls` 取承载 PR）。

**可迁移性标注**

| 结论 | 换系统是否成立 | 成立到什么程度 |
| :--- | :--- | :--- |
| 脱敏必须分「入站中性化 / 出站归一 / 历史回写归一」三段，缺一即自我回灌 | 成立 | 任何 A 提示词 + B 系统提示词叠加的代理层都成立；Word 只是让 B 不可见 |
| 反向禁令（「不要说自己是 X」）本身会成为上游安全策略的触发词，只能写正向表述 | 成立 | 与被代理模型的安全对齐强度正相关，与具体品牌无关 |
| 清洗前必须先过形状门禁（JSON / 围栏 / 转义），否则把格式问题当身份问题修 | 成立 | 适用于一切结构化输出反代，与协议选型无关 |
| 清洗器**禁止把失败改成成功**，宁可显式 502 | 成立 | 通用正确性底线，等同「不许吞异常」 |
| 词表式签名匹配必然被改写击穿，防线只能落在确定性断言 + 埋点不记正文 | 成立 | 结构性结论，非实现细节 |
| 清洗器是一条有序副作用链，必须为顺序写断言 | 成立 | 任何多步 string rewrite 管线都成立（PR #603 是纯粹的顺序 bug） |
| 334 条 marker、26 个正则、24 条 ban 词、3092 字节恢复提示词的**具体内容** | **不成立** | 0 可迁移，纯 Word / OfficeAgent 业务耦合，只作规模证据引用 |
| 把 `<app-context>` / `<skills_instructions>` / `<oai-mem-citation>` 当已知标签剥离 | 不成立 | 客户端强绑定；换客户端即换标签集 |

---

## 7. 时间线

> 日期列按**提交自身 author 偏移**归日（`git log --date=short`），逐行与仓内记录一致。
> 仅末尾 4 个提交记 `-0800`，改按本机 `+0800` 归日会落到 11-05 22:24 → 11-06 00:27，影响见 §8 口径行。

| 日期 | 短SHA | PR/Issue | 这次修了什么 | 为什么还漏 |
| :--- | :--- | :--- | :--- | :--- |
| 2026-10-16 | `d5e913a` | #153 / PR #157 | 首版 assistant 身份+思考清洗器（+189 -22，4 文件） | Word 路由无对等出站清洗 |
| 2026-10-18 | `ca5f454` | #220 / PR #224 | 引入 `transformOutsideCodeFences` 雏形，止住自证不是 Notion | 栅栏保护未接到 Word 出站链 |
| 2026-10-31 | `a871ad2` | #542 / PR #543 | 重写陈旧 Magpie/Codex GPT-5 身份提示词 | 只改入站，泄漏仍在出站与历史 |
| 2026-11-02 | `eb530dc` | #595 / PR #597 | 中性化 Codex CLI/Desktop 身份、重写 skills 头、新增 `sanitizeWordAssistantText`（+488 -9） | 未清洗已落盘的 assistant 历史；首轮 prose 未恢复 |
| 2026-11-02 | `985ad3a` | #595 / PR #599 | 首轮恢复 identity/capability prose，清洗 memory/config 提示（+90 -17） | 放行 prose 破坏严格 JSON 信封；新禁令成触发词 |
| 2026-11-02 | `71118f7` | #595 / PR #600 | 回退 prose 放行分支、删 2 条 Prompt Shield 触发措辞（+9 -31） | 当措辞问题治，未治窄触发面 |
| 2026-11-02 | `fd803ed` | #595 / PR #601 | 放宽 host capability 与 unverified path 三个正则（+9 -7） | 只放宽匹配，替换顺序仍是错的 |
| 2026-11-02 | `4519d3f` | #595 / PR #602 | 历史 assistant 合成身份归一（+74 -11） | 触发门仍建在「用户在问身份」窄前提上 |
| 2026-11-02 | `bce3fbf` | #595 / PR #603 | skills 段落剥离移到 cwd 替换之后（+4 -4，1 文件） | 顺序 bug 无顺序断言保护，同类问题会复发 |
| 2026-11-02 | `d3ca642` | #595 / PR #605 | 身份边界按有/无工具分两路、剥 `<app-context>`、补代码栅栏保留断言（+217 -52） | 模型主动自称云端 / 推诿本地执行仍无门可进 |
| 2026-11-04 | `33872a8` | #630 | 提示词重写为 local coding assistant + `tool_result` 归属（+193 -20） | 只改正向表述，出站词表无对应拒绝签名 |
| 2026-11-04 | `7689373` | #630 | 环境否认类拒答下沉 marker 表，引入 `hasCodeFence` 短路（+219 -62） | 覆盖整段 prose，未覆盖列表项与逐句变体 |
| 2026-11-04 | `80b3a75` | #630 | 提示词锚点 + 多轮推诿恢复 | 仍是逐句补，未改匹配范式 |
| 2026-11-04 | `2b2608a` | #630 | 附件与本地路径推诿清洗（+54 -7） | 只补当时那一句改写 |
| 2026-11-04 | `2b73765` | #630 | round-11 变体收口，主语无关行级正则（+338 -8，其中 m365.go +239 -7） | 词表式匹配对改写天然滞后一轮 |
| 2026-11-04 | `87f8cba` | #630 | 本地路径 + 会话附加两类漏口（+83 -7） | 同上 |
| 2026-11-04 | `fcaf18a` | #630 | 「添加到当前对话」改写变体（+77 -10，3 文件） | 同上 |
| 2026-11-04 | `00418cb` | #630 | 「附加到当前会话」漏口（+35 -7） | 同上 |
| 2026-11-04 | `911b17f` | #630 | prose 宿主推诿致 Codex 重连死循环；删「清洗成身份说明后 `end_turn`」假成功分支（+145 -8，含 5 文件） | 推诿语料无穷，本轮只封已知两条 |
| 2026-11-04 | `f028d45` | #630 | 可访问来源与工具路径推诿（+57 -8） | 同上 |
| 2026-11-04 | `66e27ed` | #630 | 「把正文贴给我」与续接承诺（+75 -5） | 同上，11-04 单日第 11 个提交（按 author date 记录时区） |
| 2026-11-05 | `8f4aa34` | #630 | 本地文件读取提示、responses 工具图片块转换、拒绝清洗（+294 -46，9 文件） | 泄漏已外溢到多模态输出转换层 |
| 2026-11-05 | `fff4617` | #630 | document/PDF 工具输出保留与本地文件读取适配（+125 -1，2 文件，openai.go） | 转换层与脱敏层职责开始混叠 |
| 2026-11-05 | `9f23b3c` | #630 | 图片/文档解析、本地文件限制与 mime 清洗（+158 -25） | 终版仍未覆盖「无签名但无依据」的回答 |
| 2026-11-05 | `f90c960` | PR #631 merge | 整簇合入 main（PR 累计 +2128 -80，13 文件，14 提交） | 见第 6 节五条失效边界 |

---

## 8. 本簇量化统计

> 全部由 `git log` / `git show --stat` / `gh pr view` / `go test` 实测得出。

| 指标 | 数值 | 取数命令 |
| :--- | :--- | :--- |
| 本簇相关提交数 | **25**（#595 系 10 + #630 系 15） | `git log --grep="#595"` / `--grep="#630"` |
| 其中非 merge 修复提交 | **21**（#595 系 7 + #630 系 14） | `git log --no-merges --grep=...` |
| 涉及 PR 数 | **8**（#597 #599 #600 #601 #602 #603 #605 #631） | `gh pr view <n> --json number,title,mergedAt` |
| SHA → PR 映射交叉核对 | 21 个非 merge 提交 **全部命中**：7 个→ #597/#599/#600/#601/#602/#603/#605，14 个→ #631 | `gh api repos/<org>/<repo>/commits/<sha>/pulls` 逐 SHA 实跑，exit 0 |
| 提交 author 偏移构成 | 全集合 25 笔 = **21 × `+0800` / 4 × `-0800`**；非 merge 21 笔 = **18 × `+0800` / 3 × `-0800`**（`f90c960` 属 merge） | `git log --date=raw` 逐笔统计 |
| 涉及文件数（#595 ∪ #630） | **13** | `git log --name-only` 去重 |
| 累计增删行 | **+3172 / -364** | `git log --grep=#595 --grep=#630 --numstat` |
| 首修 → 终修跨度 | **3 天**（2026-11-02 → 2026-11-05，跨 4 个自然日） | 首 `eb530dc` / 末 `f90c960` |
| 日期归日口径 | 按**提交自身 author 偏移**归日（`git log --date=short`）。全集合 25 笔里 4 笔记 `-0800`（`8f4aa34` `fff4617` `9f23b3c` `f90c960`）；改按本机 `+0800` 归日时这 4 个落到 11-05 22:24 → 11-06 00:27，于是「首修 → 终修跨度」一行会从 3 天变为 **4 天**（结论会翻）；而「11-04 单日 11 个提交」不变（该 11 个全为 `+0800`）。PR `mergedAt` 一律 UTC。另注意 `--date=short` **不吃 TZ 环境变量**（实测 `TZ=UTC` 下仍按提交自身偏移渲染），归 UTC 必须取 epoch | `git log --date=raw` / `git show -s --pretty=%at` |
| 字节计数口径 | 全文件字节数均按 **Go 字面量转义解码后**计（`\n` 记 1 字节），非源码行字符数 | 解析 + `unicode_escape` |
| #595 单日 PR 密度 | **7 个 PR / 87 分 58 秒**（UTC 04:18:34 → 05:46:32） | `gh pr view --json mergedAt` |
| #630 单日提交密度 | **11 个提交 / 时间戳差 11 小时 04 分**（11-04 04:15 → 15:19，均 `+0800`） | `git log --grep="#630" --date=raw` |
| 文档化 review 轮次 | **round 3 → round 13**（≥11 轮实测变体） | `grep -o "#630 round [0-9]*" word_prompt_test.go` |
| 出站脱敏词表规模 | **334 条 marker**（180 含 CJK / 154 ASCII） | 解析 `m365.go:1144` 切片 |
| 正则与替换表规模 | **26 个 `word*Re\|Pattern` + 29 处 `MustCompile`**；`wordIdentityReplacer` 32 对、`wordDispatchLabelReplacer` 18 对、品牌替换 5 对 | 解析 `m365.go` |
| 提示词红线门禁 | **24 条 `wordBannedPromptPhrases`** | 解析 `word_prompt_test.go:138` |
| 反向禁令膨胀度 | `wordOmniToolRecoveryNote` **组合值 3092 字节 / 21 处 `do not` / 4 处 `never`** | `go run` 取 `word.go:1446` 与 `:1440` 字面量经 `strconv.Unquote` 解码后 `len()` 得 2517 与 575（该行源码 2498 字符 / 2636 字节） |
| 本簇回归用例数 | **41 个顶层测试**（`TestIssue595*` 1 + `TestIssue630*` 29 + `TestWordToolRecovery*` 11） | `grep -c "^func Test..."` 分文件 |
| 测试耗时与退出码 | `1.772s`，**`exit 0`**，41 PASS / 0 FAIL | `go test ./internal/proxy -run "TestIssue595\|TestIssue630\|TestWordToolRecovery" -count=1 -v` |
| 现场泄漏原话与 `prompt_bytes` 三连数 | 3 条原话 + `135203 / 9464 / 9190` | `gh issue view 595 --json body`（Issue 正文 §1 §2，非本会话复现） |
| PR 合并时刻与增删 | 8 个 PR 的 mergedAt / additions / deletions | `gh pr view <n> --json number,title,state,mergedAt,additions,deletions,changedFiles` |
| `shape=prose` / `shape=json_object` 埋点串 | 本会话 `-v` 测试输出实见多条 `[bridge:diag]` | 同 `go test -v`，非生产日志 |
| 未实测项 | 生产链路真实上游复测（需登录态与线上端点）；`.word_threads.state` 摘要哈希漂移幅度量化；上游 334 条 marker 的线上命中率 | 未执行，不推断 |

---

## 9. 出题落点建议

> 进度的：本簇已落地的只有 **ai-infra 线的 q09 / q10** 两题（见 `questions/ai-infra/`）；
> 下面“后端线”与“ai-agent 线”只是可迁移建议，M2 尚未出题。

- **ai-agent 线**：第 1 节三行现场 + 第 3 节 ②（反向禁令自伤）。
  追问两层：「你怎么区分『清洗』和『伪造成功』」「为什么历史也要洗，只洗本轮不行吗」。
- **ai-infra 线**：第 4 节段二（形状门禁先于清洗）+ 第 6 节 `hasCodeFence` 粗闸。
  追问：「围栏整段短路和围栏内分段重写，你选哪个，代价各是什么」。
- **后端线**：第 3 节 ③（有序副作用链的顺序 bug）+ 第 6 节脱敏与续接缓存耦合。
  追问：「一条 8 步字符串改写流水线，你怎么设计防线让它不靠人记住顺序」。
