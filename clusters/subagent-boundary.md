# `subagent-boundary` · 子 Agent 与云端工具的跨轮泄漏与封禁层位选择

> 语料真身：`/Users/mac/Code/notion-code-bridge`（只读取证，HEAD `678e919`，全仓 789 提交）。
> 锚点：Issue #69 / #156 / #211 / #289 / #351 / #403，PR #71 / #73 / #158 / #160 / #216 / #290 / #408。

---

## 先说人话

云端自带工具能力，本地又是靠正文里的 JSON 来执行动作，那禁令到底写在哪一层才拦得住。40 个提交、跨 11 天，最后落在三层：入口默认关、每轮都检测、客户端把工具裁掉。

顺带留下一个反身问题：用来禁令的提示词文案本身也在吃预算，越写越长会把预算吃空。

## 1. 现象与背景

**系统在链路里的位置**

- `notion-code-bridge` 是本地 Claude Code CLI 与 Notion `personal_agent` 线程协议之间的网关：`createAgentThread` / `sendEventToAgentThread` 把工具调用塞进**消息正文**，由本地启动器解析执行，下一轮再回填 `LOCAL TOOL RESULT`。
- 关键约束：桥接层的协议注入全部落在 `user` 角色，而上游服务端自带约 **27k 字符根 `system` 提示词 + 25 个原生工具声明**（`search`、`view`、`create-pages`、`notion_spawn_session`、云端容器 `bash` 等）。
  凭据：`docs/pitfalls/05-launcher-and-operations.md:15`（pitfall #23 ②，当轮 `grep -n "27k"` 定位）。

**触发条件**

- 用户说「开子 Agent」「本地子 Agent」「画一张 SVG」，或第 2/3/4 轮追问「你能读写 Notion 页面吗」「你真的不是 Notion 吗」。
- 模型在 `tools` 为空、或同一轮混排（先调云端原生工具、再吐本地 JSON 工具调用）时最容易翻车。

**影响半径**

- 子 Agent 落到 Notion 云端容器，读不到本机文件，主会话拿不到 `tool_use`，`SendMessage` 续聊断链。
- 云端产物写成 `session-file:///home/user/workspace/...`，在用户 Mac 上根本不存在，用户看到「文件生成了但打不开」。
- 现场样本（`docs/pitfalls/03-session-and-recovery.md:28`，pitfall #47）：线上**线程 `1f794868` `seq=111`** 调云端 `bash` 写 `/tmp/ins.rs`，**线程 `24e03ba4` `seq=130`** 调原生 `view_image`，两处均绕过了当时的运行期封禁。

---

## 2. 首版方案

| 项 | 内容 |
| :--- | :--- |
| 提交 | `156cc3b`（2026-10-14），PR **#71**，Issue **#69** |
| 体量 | 6 files，**+74 / −4** |
| 思路 | 纯提示词分流：`agentThreadPromptHead` / `agentThreadFollowUpHead`（`internal/proxy/agent_thread.go:429`、`:433`）+ `LOCAL ACTION PROTOCOL`（`internal/proxy/tools.go:558`）写入 `Subagent routing (Local vs Cloud)` |
| 同时铺的另两层 | `7e9c9a1`（2026-10-14，PR **#73**）落 `applyAgentSubagentDefaults`（`internal/proxy/agent_subagent.go:198`，调用点 `internal/proxy/anthropic.go:1051`），把子 Agent 的 `haiku` 重写为 `sonnet-5.5 + effort=high`，避开 400 |
| 前置背景 | `64bac86`（2026-10-13，经 PR **#41** 合入 / Issue #18）在启动器侧做工具集裁剪：`BASE_TOOLS`（`claude-notion.py:291`）、`DEFAULT_EXTRA_TOOLS`（`:305`）、`effective_extra_tools`（`:423`）、`subagent_tools`（`:433`），并把实际下发的 `--tools` 打到 stderr（`:4373`） |

**当时的取舍**：首版刻意留了云端逃生门 —— 提示词原文写「Use Notion's built-in cloud subagent **ONLY when** the user explicitly asks for a cloud/Notion subagent」。

---

## 3. 失败模式（含被否决的替代方案）

**① 软约束交给模型自评，必然回漏。**
"是否显式要求云端"由模型自己判定，而服务端 27k 根 `system` + 25 条原生工具声明在多轮后压过 `user` 轮指令，模型翻案自称 Notion 或声称「我这里有 Notion 的工具，理论上可以用」。

**② 第一版运行期拦截落错分支（`1c10be6`，2026-10-16，PR **#158** / Issue #156，3 files，+119 / −7）。**
`agentTranscriptBlockedWorkspaceOrCloudTools` 被写在 `if isPlainTextReply {` 内且带 `emptyContinues == 0` 一次性条件：同轮「先调云端原生工具 + 再输出本地 JSON 工具调用」时 `v.Kind == toolTextCalls`、`isPlainTextReply` 为 `false`，拦截器整块被跳过；流式分支（`96e29ca`，2026-10-17）还额外挂了 `tooled &&` 前置。

**③ 文本兜底正则误伤（`2e92346`，2026-10-16，PR #160 / Issue #156，6 files，+72 / −51）。**
最初只判 `strings.Contains(text, "session-file://")`，于是本地 `Edit` 参数里引用该 URL 的合法调用也被拦。
凭据：`internal/proxy/agent_thread.go:343` `hasSubstantiveRecoveredReply` / `:351` `hasRecoveredPostToolOutput` 即为消掉这个误伤而拆出来的两级判据。

**④ 反例补丁开出新洞（`51eb596`，2026-10-18，PR **#216** / Issue #211，3 files，+235 / −11）。**
为「模型误调不可用原生工具后已自愈」加豁免：`erroredTools[id] && maxAssistantSeq > toolSeq && recoveredOutput → continue`。
副作用：`notion_spawn_session` 报错后"自愈"也一并被豁免。
实测代价（pitfall #32，`docs/pitfalls/05-launcher-and-operations.md`）：`seq=33` 误调原生 `Bash` 得 `Tool 'Bash' is not available.`，`seq=38` 已给出 **1,238 字**完整结论，却被整轮丢弃并触发**约 9 分半钟**的原位续问。

**⑤ 出口面没收。**
`/v1/cloud-agent`（`790164a`，2026-10-13，经 PR #31 合入，11 files，**+691 / −40**）启动即无条件挂载，进程一起来就生成 `.cloud_agent.state.lock`，等于旁路常驻。

**被否决的替代方案（据记录）**

- *只在提示词层收紧措辞*：`350af36`（2026-10-16，经 PR #156 合入 / Issue #141 #153，8 files，+101 / −31）把 `Subagent routing (Local vs Cloud)` 改为 `(Local Only)`（现 `internal/proxy/tools.go:558`），删掉云端例外；但仍拦不住已声明的原生工具，最终只作为第一层保留。
- *直接删除上游原生工具声明*：不可行，27k 根提示词与工具清单由服务端注入，请求侧无法裁剪。
- *彻底删掉云端派发能力*：被否，保留底层代码与独立 `/v1/cloud-agent` 接口，改为配置开关默认关闭（凭据：`docs/pitfalls/02-subagent-and-tools.md:11` pitfall #6「保留底层代码与独立 `/v1/cloud-agent` 接口」）。
- *靠 `CLAUDE_NOTION_DISABLE_TOOLS` 关核心工具*：被否，核心工具名（`Read/Edit/Write/Bash/Glob/Grep/Skill/Agent`）走该变量直接 `raise ValueError` 而非静默忽略（`claude-notion.py:414-421`），防止误删执行面后静默降级。

---

## 4. 终版方案

**收口提交**：`c34c1a4`（2026-10-19），PR **#290**，Issue **#289**，8 files，**+213 / −28**。三层同时落位：

- **默认关闭（控制面收口）**
  - `internal/proxy/config.go:94-97` 新增 `proxy.cloud_agent_enabled`，注释即「Default false (disabled)」；环境变量 `CLOUD_AGENT_ENABLED`（`:357`）。
  - `internal/proxy/cloud_agent.go:502-524` `NewConfigurableCloudAgentHandler` 惰性建实例，未开启直接 `403 cloud_agent_disabled` 且**不创建 `.cloud_agent.state.lock`**。
  - 挂载点改造：`cmd/notion-manager/main.go:232`。

- **逐轮拦截（不再分支相关）**
  - `internal/proxy/agent_thread.go:2144`：去掉 `if isPlainTextReply` 包裹与 `tooled &&` 前置，`toolTextCalls` 混排轮与 `tooled == false` 轮一律先检测；续问上限从 1 次放宽到 **2 次**（`agent_thread.go:2148`，另一路径 `:2076`）。
  - 流式侧同步去掉 `tooled` 门控（`agent_thread.go:1968`）。

- **云端子 Agent 永不豁免**
  - `internal/proxy/agent_thread.go:361` 新增 `isCloudSubagentToolName`，覆盖 `notion_spawn_session` 及 `spawn_session` / `spawn_subagent` / `cloud_subagent` 三条 substring；`:400` 处让 #216 的自愈豁免对它失效。
  - 白名单只留 3 个内部工具：`context_compaction` / `search_session_history` / `read_session_event`（`agent_thread.go:394`）。

**两段尾修（同根因外溢）**

- `13cf1d8`（2026-10-23，PR **#352** / Issue **#351**，6 files，+86 / −4；入 main 时走 `01dc6cb Merge branch 'codex/issue-351-blocked-continuation'`，无 `Merge pull request` 句式）：受限工具续问被上游 `400 UserValidationError` 时不再退化成 `ErrEmptyResponse`，改为返回脱敏 502 分类（现象是面板 500 空回复、网关访问日志却 200）。
- `dae0679`（2026-10-25），PR **#408**，Issue **#403**，6 files，**+139 / −31**：把同一封禁口径搬到 Word/M365 路由 —— `wordIdentityReplacer`（HEAD 口径 `internal/proxy/m365.go:1038`，`wordNeutralIdentity` 在 `:1035`，`sanitizeWordSystem` 在 `:2202`；提交态 @dae0679 则为 `:818-862`）清洗 **4 类**官方 CLI 身份前缀（交互式主会话、SDK 逗号变体、`Claude Agent SDK`、内置子 Agent `Explore` / `general-purpose`），并对 `wordSonnetConversationNote` / `wordSonnetToolNote` 对齐权限边界措辞（HEAD 口径 `internal/proxy/word.go:1426`、`:1430`；提交态 @dae0679 为 `:711`、`:715`）。

---

## 5. 防线

**门禁断言（当轮实跑，全部 `exit 0`）**

- `go test ./internal/proxy/ -run 'TestIssue289CloudSubagentAndBlockedToolsAllBranches|TestAgentBlockedNotionWorkspaceToolOrSandboxInterceptedInPlace|TestAgentThreadSubagentRoutingProtocol' -count=1 -v` → `ok notion-manager/internal/proxy 1.279s`。
  `internal/proxy/agent_thread_test.go:1297` 共 **4 个 subtest**，两条关键反向断言：
  `errored notion_spawn_session is never excused by self-recovery`（断言 `blocked == ["notion_spawn_session"]`）与
  `local JSON tool call mentioning session-file in arguments without native tool is not falsely blocked`（断言 `len(blocked) == 0`），另有 `intercepts notion_spawn_session even when tooled is false` 锁死 #289 的分支回归。
- `go test ./cmd/notion-manager/ -run 'TestNewMux_CloudAgentDisabledByDefaultAndConfigurable' -count=1 -v` → `ok ... 0.489s`（`cmd/notion-manager/main_test.go:706`：断言 403 + `"cloud_agent_disabled"` + 锁文件 `os.IsNotExist` + 显式开启后穿透到 `404 account_unavailable`）。
- `go test ./internal/proxy/ -run 'TestAgentBlockedToolContinuation' -count=1` → `ok ... 0.516s`（`internal/proxy/agent_blocked_continuation_test.go`，64 行：断言 `Kind=failed / Status=502 / ShouldRetry=false`，并禁止 `"notion"`、`"bash"`、上游私有 message 出现在客户端文案）。
- `python3 -m unittest test_claude_notion.SubagentLauncher test_claude_notion.DefaultAndExtraTools -v` → `Ran 23 tests in 0.004s / OK`（含 `test_core_tools_cannot_be_disabled`、`test_disable_wins_over_extra`、`test_prompt_routes_default_and_local_subagents_to_agent_tool_and_cloud_to_notion`）。

**测试体量分布（防线密度）**

| 文件 | 行数 |
| :--- | ---: |
| `internal/proxy/agent_thread_test.go` | 1,395 |
| `internal/proxy/agent_subagent_test.go` | 936 |
| `cmd/notion-manager/main_test.go` | 790 |
| `internal/proxy/cloud_agent_test.go` | 323 |
| `internal/proxy/agent_blocked_continuation_test.go` | 64 |
| `test_claude_notion.py` | 2,913 |

**尺寸门禁（拦封禁文案无限膨胀）**

- `internal/proxy/agent_thread_test.go:915` 断言 `len(agentThreadFollowUpHead) > 645` 即失败；当轮用 Go `strconv.Unquote` + `len()` 实测 **638 B**（Sol 变体 **631 B**），加 `agentThreadPromptTail` **339 B** = 头尾合计 **977 B**，压在 pitfall #10 的 1000 B 预算与续轮总预算 120,000 B（`internal/proxy/agent_size.go:26`）以内。
  字节口径：按 Go `len()` 即 UTF-8 字节计（`\n` 记 1 字节）；`agentThreadFollowUpHead` 实为纯 ASCII，638 B 同时等于其字节长。
  口径分叉（独立发现）： pitfall #23 文档写的是「`<= 641` UTF-8 字节」，而单测断言上限是 **645**，两者不一致（文档那个 641 已滞后）；引用时以 `agent_thread_test.go:915-961` 的可执行断言为准。

**埋点落位**

- 拦截发生在续轮时打 `[agent-thread] thread %s finished turn at seq %v with blocked Notion workspace/cloud tool (%v); sending in-place continuation (%d/2)`，只记 thread 短 ID、seq 与工具名，不记正文（实跑日志可见 `notion_spawn_session` 命中）。

---

## 6. 时间线与量化统计

### 时间线

| 日期 | 短 SHA | PR/Issue | 这次修了什么 | 为什么还漏 |
| :--- | :--- | :--- | :--- | :--- |
| 2026-10-13 | `790164a` | PR #31 | 上线 `/v1/cloud-agent` 云端派发 API（+691/−40） | 无条件挂载，启动即建锁文件，留了常驻旁路 |
| 2026-10-13 | `64bac86` | PR #41 / Issue #18 | 启动器 `--tools` 白名单裁剪 + `DISABLE_TOOLS`，回打实际工具名 | 只裁客户端侧工具面，管不到 Notion 服务端 25 条原生声明 |
| 2026-10-14 | `156cc3b` | **#71 / #69** | 提示词分流 `Subagent routing (Local vs Cloud)`，默认走本地 `Agent` | 云端例外由模型自评，多轮后被服务端根提示词压倒 |
| 2026-10-14 | `7e9c9a1` | **#73** | 子 Agent 默认重写为 `sonnet-5.5 + high` | 只治模型 400，与工具边界无关，泄漏面不动 |
| 2026-10-16 | `1c10be6` | **#158 / #156** | 首次运行期拦截 `agentTranscriptBlockedWorkspaceOrCloudTools` | 挂在 `if isPlainTextReply` 且 `emptyContinues == 0`，混排轮整块跳过 |
| 2026-10-16 | `350af36` | PR #156 / Issue #141 #153 | `tools.go` 口径收紧为 `(Local Only)`，删云端例外 | 仍是提示词层，声明还在就不拦调用 |
| 2026-10-16 | `2e92346` | PR #160 / #156 | 拦 Opus 5.5 生成 SVG 回落 `session-file://` | 裸 substring 匹配，误伤本地 `Edit` 参数含该 URL |
| 2026-10-17 | `96e29ca` | PR #187 | 流式 prose 分支接入拦截 | 前置条件写成 `tooled &&`，`tooled=false` 轮不检 |
| 2026-10-18 | `51eb596` | **PR #216 / Issue #211** | 加「已自愈回合」豁免，避免丢弃长文回答 | 豁免没排云端子 Agent，`notion_spawn_session` 报错也算自愈 |
| 2026-10-19 | `c34c1a4` | **#290 / #289** | 全分支逐轮拦截 + 云端子 Agent 永不豁免 + `/v1/cloud-agent` 默认关 | 只覆盖 Notion 路由，Word/M365 侧同症状未修 |
| 2026-10-23 | `13cf1d8` | **PR #352 / Issue #351** | 续问被 `400 UserValidationError` 时返回脱敏 502 | 属可观测性收口，非新泄漏 |
| 2026-10-25 | `dae0679` | **#408 / #403** | Word/M365 侧清洗 4 类官方 CLI 身份前缀，对齐工具提示词边界 | 身份前缀是枚举名单，新宿主文案仍需加条目 |

### 量化统计

取数口径图例：**[A]** = 当轮实跑 `git log --grep/--pretty/--date=short`；**[B]** = 当轮实跑 `git show --stat/--shortstat/-S<符号>`；**[C]** = 当轮读源文件（`grep -n` / `sed` / `wc -l`）；**[D]** = 当轮实跑测试命令；**[E]** = 仅来自仓内文档记录，未复测；**[F]** = PR 号由 `gh api repos/<org>/<repo>/commits/<sha>/pulls` 交叉核对（行号一律以 HEAD `678e919` 为准，引提交态行号必须标 `@<sha>`）。

- **簇相关提交**：**40 个** [A][B] —— 关键词 `git log --grep`（subagent / cloud-agent / native tools / workspace tools / session-file / blocked / SendMessage）并集 `git log -S` 符号检索并集两文件路径 `-- internal/proxy/agent_subagent.go internal/proxy/cloud_agent.go`，`sort -u | wc -l`；含 merge 与纯文档提交。
- **核心改码/门禁提交**：**14 个** [A]（上一条剔除 merge 与 docs-only 后逐条 `git log -1` 复核）→ 合计 **+3,256 / −361** [B]（14 次 `git show --shortstat` 逐条手工累加）。
- **涉及文件**：14 个核心提交并集 **34 个文件** [B]（`git show --name-only` 后 `sort -u`）；40 个相关提交并集 **104 个文件** [B]。
- **首修 → 终修跨度**：首修 `156cc3b`（2026-10-14）→ 收口 `c34c1a4`（2026-10-19）**5 天**；→ 跨模型尾修 `dae0679`（2026-10-25）**11 天**（自引入面 `790164a` 2026-10-13 起算 **12 天**）[A] 取 author date + `python3 datetime` 求差。
  时区口径（必须说清，否则结论会漂）：以上天数按 **commit author date 原而不同offset 归日**（仓内混用 +0800 与 -0400）；改按 **UTC 归日**则 `c34c1a4` 落在 2026-10-20T02:53Z、`dae0679` 落在 2026-10-24T19:51Z，两个区间变成 **6 天** 与 **10 天**（[F'] 实测：`git log --date=raw` 取 epoch 后 `python3 datetime.fromtimestamp(..., UTC)`）。结论不反转（同为量级与先后），但天数随时区 ±1。
- **封禁名单**：云端子 Agent 匹配规则 **4 条**（1 精确名 + 3 substring）[C] `agent_thread.go:361-366`；运行期白名单 **3 个**内部工具 [C] `agent_thread.go:394`；续问上限 **2 次** [C] `agent_thread.go:2076`、`:2148`。
- **上游不可控面**：约 **27k** 字符根 `system` + **25** 条原生工具声明 [E]，出自 `docs/pitfalls/05-launcher-and-operations.md:15`（pitfall #23）；**未实测**（服务端注入，请求侧抓不到原始根提示词），只能采信仓内记录。

### 散落数字的出处对账

| 数字 | 出处 | 口径 |
| :--- | :--- | :--- |
| 各提交文件数与 +x/−y | `git show --stat` / `--shortstat` | [B] 当轮实跑 |
| 现场线程 `1f794868 seq=111`、`24e03ba4 seq=130` | `docs/pitfalls/03-session-and-recovery.md:28` | [E] 文档记录，未复现 |
| `seq=33` 误调、`seq=38` 的 **1,238 字**、**约 9 分半** 续问 | `docs/pitfalls/05-launcher-and-operations.md:24` pitfall #32 | [E] 文档记录，未复现 |
| `agentThreadFollowUpHead` **638 B**、Tail **339 B**、Sol 变体 **631 B** | 读 `agent_thread.go:433` 等字面量后用 Go `strconv.Unquote` + `len()` 计数（`\n` 记 1 字节） | [C] 当轮实测 |
| 预算 **645 B**、头尾合计 **977 B ≤ 1000 B** | `agent_thread_test.go:915-916` 断言 + pitfall #10 | [C] 读文件 |
| 续轮总预算 **120,000 B** | `internal/proxy/agent_size.go:26` | [C] 读文件 |
| 测试文件行数表（1,395 / 936 / 790 / 323 / 64 / 2,913） | `wc -l` | [C] 当轮实测 |
| `Ran 23 tests / OK`、三条 `go test` 的 `ok ... 1.279s/0.489s/0.516s` | 当轮实跑测试命令 | [D] 见第 5 段 |
| 全仓 **789** 提交、HEAD `678e919` | `git rev-list --count HEAD` | [A] 当轮实跑 |
| 本簇 PR 号（#31 #41 #71 #73 #156 #158 #160 #164 #187 #216 #219 #290 #352 #408） | `gh api repos/<org>/notion-code-bridge/commits/<sha>/pulls`，逐提交 13 次 | [F] 当轮实跑，全部 exit 0 |
| `51eb596` = PR #216（`merged=true`，`merged_at=2026-10-18T15:28:19Z`，`merge_commit_sha` 就是 51eb596 本身） | `gh api pulls/216` + `git log --merges \| grep -c "#216"` → 0 | [F] 当轮实跑 |

### 失效边界

- 拦截只能「检测 + 重问」，代价是每轮最多 2 次 continuation；若上游对续问返 400，整轮判失败，不可静默重放（#351 现场）。
- 文本兜底依赖中英措辞样本库（`cloudSandboxTextLeakPattern`，`internal/proxy/agent_thread.go:525`），换宿主模型或换语言后新的翻案句式仍会漏。
- 「自愈豁免」与「云端封禁」是同一条 `if` 的相反方向（#211 vs #289），靠工具名硬名单切分；上游新增云端工具名需改代码，不是配置项。
- `/v1/cloud-agent` 显式开回 `true` 即重新引入旁路面，默认关闭只保护未配置状态。
- 未实测项：`agentTranscriptBlockedWorkspaceOrCloudTools` 在真实高并发多会话下的误拦率（本机只跑单测，未压线上流量）。
- 未实测项：上游 27k 根 `system` 与 25 条原生工具声明的当前真实字节/条数（依仓内文档记录，未抓包复测）。
- 未实测项：pitfall #32 的 1,238 字与约 9 分半钟、pitfall #47 的两个线上线程 seq，均为文档留痕，本次未构造同型复现。
- 口径陷阱（归簇时实际踩到的坑，两条）：
  ① commit message 括号里的编号绝大多数是 **Issue 号**，与合入它的 PR 号不同（`156cc3b` 写 `(#69)` 但入 main 走 PR **#71**；`64bac86` 写 `(#18)` 实为 PR **#41**；`dae0679` 写 `(#403)` 实为 PR **#408**）。
  ② 用 `git log --merges --ancestry-path <sha>..HEAD` 反查会误判 **squash / 非 `Merge pull request` 句式** 合入的提交：`51eb596` 被错归为 PR #254（实为 PR **#216**，`gh api pulls/216` 返 `merged=true` 且 `merge_commit_sha` 就是该提交本身）；`13cf1d8` 被误判为「无 PR」（实为 PR **#352**）。
  本文 PR 号一律改用 [F] 口径（`gh api commits/<sha>/pulls`）交叉核对，不照抄 commit message，也不只靠 merge 文案。

### 可迁移性标注

- **强成立（换系统照搬）**：控制面必须在传输层而非提示词层；三层顺序 = 入口默认关闭 → 逐轮（分支无关）检测并原地重问 → 客户端裁剪工具面；对「最危险的那一类能力」设**永不豁免**名单，与「可自愈」类豁免分开维护；错误码与不可外泄串用反向断言锁死。
  适用对象：MCP 网关、IDE Assistant 转远端推理、Copilot BYO-model、任何「宿主自带原生工具 + 代理注入协议」结构。
- **弱成立（需重写）**：工具名名单、中文翻案正则词表、`Agent`/`SendMessage` 本地协议形状、645 B 头尾预算，全部绑定 Notion 宿主与 Claude Code CLI，换系统只留方法不留常量。
