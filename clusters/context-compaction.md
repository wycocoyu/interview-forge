# 簇 · context-compaction｜长上下文窗口与自动压缩

主线问题：压缩链路怎么区分「可压缩」与「摘要无效」，并保证压缩证据原子写不丢。

素材仓（只读）：`/Users/mac/Code/notion-code-bridge`，主分支 HEAD `678e919` [A]。

锚点 Issue：#365（Word 长任务审计，2026-10-23T10:50:59Z 开 → 10-31T06:34:43Z 关）[E-gh]、#404（Perplexity 1M 路由，10-24T19:06:38Z → 10-25T08:13:58Z）[E-gh]、#595（Word 宿主身份泄漏，11-02T04:02:36Z → 04:18:35Z）[E-gh]。

口径图例（按协调员规则 3）：

- **[A]** 实跑 `git log` 计数或列表

- **[B]** 实跑 `git show --stat / -S / -s` 或 `git cat-file`

- **[C]** 当轮直接读源文件得到的 `文件:行`

- **[D]** 当轮实跑测试命令，附退出码

- **[E-doc]** 仅仓内文档记录，本人未复测

- **[E-gh]** `gh issue view` 返回的元数据

> [!NOTE]
> 日期与时区口径（按协调员 #15 补记）：本文所有日期与时钟取 **author date 的原始偏移**（即 `git log --date=short` / `git show` 头行所显示），未做本地归一。
>
> - 41 个相关提交的 author offset 分布为 `-0400` 24、`-0700` 9、`+0800` 7、`+0000` 1 [B] `git log --date=raw`，确实混用四个时区
>
> - 因此时长与间隔类结论（13m01s、3h11m09s）不受时区影响：同一对提交取同一 epoch 差
>
> - 受影响的只有「归日」：集合内实测有 **5 笔** 在两种归日下不一致 —— `fcde4d4` / `690087a` / `ce7bfa0` / `e6f7f71`（author 记 2026-10-13 -0700 → UTC 10-14）与 `e09c71a`（author 10-14 -0400 → UTC 10-15）[B] `git log --date=raw` 逐笔换算；首尾锚点 `c17ebf1`、`fea673e`、`f42f75b` 均不跨日，所以 20 天跨度结论在两种口径下都成立

> [!IMPORTANT]
> #595 主线属 `identity-scrubbing` 簇。本簇只取它的一条旁证：该批 `m365.go` 提交里与压缩相关的只有 `wordHistoryShrinkable` 的调用点（`m365.go:229` [C]），身份清洗与预算分类是两条独立根因，不并成一条时间线。

---

## 先说人话

对话太长塞不进模型，于是有了「压成摘要再发」这一套。这一簇讲三件事：怎么区分「压一下就好」和「压了也没用」；怎么判断给出的摘要算不算合格；以及为什么状态和它的校验值必须一次写完。

值得警惕的一点是：这一簇最后两次改动不是把防线收紧，而是把标准放宽了。

## 1. 现象与背景

### 系统在链路里的位置

```
Claude Code / Codex / OpenCode / Codex Desktop
        ↓  客户端自认为的「上下文窗口」
本地 Bridge :18081 ／ 云端 Bridge :18083
        ↓  三条上游硬限制各不相同
Notion Agent Thread ｜ Word(M365) ｜ Perplexity
```

Bridge 是有状态中转：客户端每轮提交完整历史，Bridge 决定续哪条远端线程、能塞多少字节、压缩产物能不能信。

### 触发条件

- 客户端侧：`estimatedInputTokens` 越过自动压缩阈值，发起 `/compact` 或 Auto-Compact 摘要请求 [C]

- 服务端侧：Notion 在约 100k token 处自行渐进压缩转录，出现 `context_compaction` 实体（`docs/agent-thread-compaction.md` 第 3 节）[E-doc]

- 客户端侧：Claude Code 原生 microcompact 把较早的 `tool_result` 正文替换为 `[Old tool result content cleared]`（常量 `agent_thread_store.go:500` [C]）

- 预算侧：出站提示词超过 agent 路径 170,000 / 120,000 字节，或 Word 路径 1 MiB [C]

### 影响半径（每条附取得方式）

| 维度 | 数值 | 取得方式与出处 |
| :--- | :--- | :--- |
| 早期自动压缩窗口 | `40000` | [B] `git show e09c71a -- claude-notion.py` 该行由 `-` 改 `+` |
| 扣输出预留后有效窗口 | `20k`（40000 − 20000） | [E-doc] `docs/pitfalls/01-context-compaction.md:11` |
| 扣摘要缓冲后触发阈值 | `7k`（20000 − 13000） | [E-doc] 同行 |
| 首轮基础上下文 | `31,561 tokens` | [E-doc] 同行，本人未复测 |
| 首轮构成 | `CLAUDE.md` 48KB + `Tools` 15KB + `SessionStart` 73KB | [E-doc] 同行 |
| 越线倍数 | ≈ 4.5×，第 1 轮即越线 | 本文件由上行两数相除计算 |
| 受害面 | 主会话 `Ccr` 与共享进程环境变量的本地子 Agent `inProcessRunner` 同时中招 | [E-doc] 同行 |
| agent 出站预算 | 建线程 `170000` / 跟进 `120000`（JSON 字符串内容字节） | [C] `internal/proxy/agent_size.go:25-26` |
| Word 出站预算 | `1 << 20` = 1,048,576 字节 | [C] `internal/proxy/m365.go:24` |
| 工具 schema 压缩触发 | `80000` 字节 | [C] `internal/proxy/tools.go:75` |
| 错误码被掩盖 | Claude Code 把所有 413 换成 `Request too large (max 32MB)` | [E-doc] `docs/notion-agent-limits.md:64`，含 413/400 对照复测记录 |

最后一行是本簇的放大器：413 让客户端看不到真实预算与恢复建议，自动压缩也就不会被正确触发（Issue #185，标题即此，2026-10-17T14:56:54Z 开单）[E-gh]。

---

## 2. 首版方案

| 项 | 值 | 取得方式 |
| :--- | :--- | :--- |
| 提交 | `fea673e` 2026-10-13 Re-base Claude Code /compact continuations onto the bound Notion thread | [A][B] |
| PR / Issue | PR #40（merge `8859ca4`，2026-10-13）／ Issue #13 | [A] `git log --ancestry-path --merges --grep="Merge pull request" fea673e..main` 末条 |
| 体量 | 12 文件，+1553 / −7 | [B] `git show --stat fea673e` |

新增文件与行数 [B]：

- `internal/proxy/agent_compaction.go` +351

- `internal/proxy/agent_compaction_test.go` +600

- `internal/proxy/agent_summary_fingerprint.go` +113（另 `..._test.go` +117）

- 两份客户端指令快照 `claude-code-2.1.280/2.1.296-summary-instruction.txt`（各 106 行）

同批次（2026-10-13 一天内四个 PR 连发）[A][B]：

| SHA | PR（merge） | 加了什么 | 体量 |
| :--- | :--- | :--- | :--- |
| `c3007bd` | #44（`3fcb4a4`） | `/compact <focus>`，focus ≤ 4096 字节前后缀严格指纹 | 5 文件 +439 |
| `7efa067` | #47（`298e5b5`） | `usage_estimate.go` +160 估 `input_tokens`；2.1.296 auto-compact | 12 文件 +1284 |
| `8e511c4` | #48（`8fdd1fa`） | 首次注入 default auto-compact window、Stage 2 截断 | 7 文件 +144 |
| `690087a` | #54（`5ba640e`） | 服务端压缩后补发上下文；接受工具循环中途 auto-compact | 8 文件 +199 |

当时的思路（四层，对应 `docs/agent-thread-compaction.md` 第 1 节 [E-doc]）：

1. 对表客户端窗口与触发阈值

2. 一次性旁路线程生成摘要（`beginSidecarLocked`，`internal/proxy/agent_compaction.go:629` [C]）

3. 记摘要 SHA-256，续接时哈希校验后原地 re-base

4. 超预算时把完整源卸载为 `.txt` 附件，内联只留预览

---

## 3. 失败模式

四条独立根因链，同一天（2026-10-17）最能看出差别。

### 链 A · 把「窗口」当成一个数（实际是四个口径）

- 混淆项：客户端展示窗口 ／ 压缩触发阈值 ／ 上游提交预算 ／ HTTP body 大小

- 后果链：`40000 → 200000 →` Sol `1000000 →` Perplexity 目录 `200000 → 1000000`（`eedddab`）→ Word 目录 1M（`c9888e9`）

- 改动次数：`claude-notion.py` 中 `AUTO_COMPACT` 相关提交 **5 个** [A] `git log --oneline -S "AUTO_COMPACT" -- claude-notion.py | wc -l` → 5

- 被否决的替代方案：把预算调成 32 MB。否决理由写在 `docs/notion-agent-limits.md:39` [E-doc]：会让 170 KB 到 32 MB 之间的请求跳过裁剪触发点，而 #185 已观测到较小样本被拒

- 支撑否决的实测 [E-doc] `docs/notion-capacity-probe.md:97-105`（2026-10-17，62 次真实提交 = 47 轮测量 + 15 个跟进种子，每账号限 40 样本，本人未复跑）：

  | 模式 | 策略字节 | 线字节 | 结果 |
  | :--- | :--- | :--- | :--- |
  | Create | 204,200 | 204,714 | 3/3 完成，三个锚点全对 |
  | Create | 204,316 | 204,830 | 3/3 显式 HTTP 400 ValidationError |
  | Follow-up | 136,100 | 136,484 | 3/3 完成，锚点全对 |
  | Follow-up | 136,146 | 136,530 | 3/3 HTTP 500，无匹配 intent（歧义写入） |

  另两条同表：170,000 字节引号/反斜杠密集样本展开为 340,276 线字节被 400；等价 120,000 跟进同样被 400

### 链 B · 摘要「收下了但没用」（可压缩 ≠ 摘要有效）

| 阶段 | SHA / PR | 漏在哪 | 取得方式 |
| :--- | :--- | :--- | :--- |
| 1 | `2ef6dab` / PR #92（Issue #91） | `normalizeSummary` 只截 `<summary>` 内部算哈希，客户端 `formatCompactSummary` 保留标签后尾巴 → 续接哈希不匹配，报 `400 [bridge:diverged]` | [A][B] |
| 2 | `b56ecbe` / PR #217 | 只区分「摘要轮次空正文」与「缺读源证据」，非空的进度叙述仍被当摘要收下 | [B] diff |
| 3 | `208872c` / PR #217 | 加 `validSummaryReply` 拒进度型摘要，但门槛过宽，误伤未挂源附件的正常摘要轮 | [B] diff |
| 4 | `34eec44` / PR #217 | 收窄为 `turn.currentSource() != nil` 才校验（现 `agent_thread.go:2063` [C]） | [B][C] |

- 被否决的替代方案一：把摘要校验并入 `normalizeSummary` / `summaryDigest`。代码注释明写禁止，理由「The continuation deliberately carries untagged text」[C] `internal/proxy/agent_compaction.go:220-223`

- 被否决的替代方案二：硬编码某个 Hook 的统计文案正则。改为结构性容忍：按 `\n----\n` 分隔、脚注 ≤ 2048 字符且不得含 `<summary>`，再比 `AuxSummaryLen` 前缀的 SHA-256 [C] `agent_compaction.go:264-300`

### 链 C · 证据写得不原子（本簇最硬的一条）

`44af224`（2026-10-17 14:50:06，author 原偏移 -0400）首次承认原生 microcompact：链不匹配时允许「仅清空 tool_result」的续接证明，但把 `rec.Microcompact` 刷新写在 `beginKeyed` 返回后的 `defer` 里 [B]。

漏点（`git show a027967 -- internal/proxy/agent_binding.go` 删掉的那段 `defer`）[B]：

- 历史更新（`PrefixLen/PrefixHash/ConvLen/ConvHash`）在持锁正文里写，证明刷新在函数返回后**第二次抢 `s.mu`** 写

- `defer` 只在 `err != nil || turn == nil || turn.rec == nil` 时跳过，被拒轮次的记录仍可能被刷新

- 于是存在观察窗口：历史已推进、证明还是旧的（或相反），下一轮 `matchesMicrocompact` 判假，绑定线程被当 diverged 重建

三步收口 [B][C]：

1. `a027967`（15:03）抽出唯一写入口 `setConversationHistory`（`agent_thread_store.go:534-543`），历史与证明同写，注释「Fresh proof slices keep shallow Prev snapshots immutable for rollback and recovery」

2. 证明只在 `rec.ClientKey != ""` 时生成，且「Existing proof is immutable until history advances」（同提交，`agent_binding.go` 重放分支）

3. `7730081`（14:57）把**同一条受限证明**复用到未确认回合恢复路径 `unacceptedTurnSuperseded`，注释「This only authorizes the transcript probe; it does not assume submission failed」

- 为什么证明要多绑一层：普通 conv digest 故意不哈希助手文本与工具参数，所以 `agentMicrocompactDigest` 额外绑定 `ToolCalls + AttachmentCount + ToolAttachments`，防止「换了工具调用参数」伪装成合法清空 [C] `agent_thread_store.go:502-515`

- 被否决的替代方案：对旧 state 文件放宽判定。`matchesMicrocompact` 在 `MicrocompactConvHash != ConvHash` 时直接 `return false`，注释「Legacy records cannot prove which result was cleared」[C] `agent_thread_store.go:544-546`

### 链 D · 伪造 token 数字（#365，两次提交相隔 13m01s）

| 时间 | SHA | 做法 | 缺陷 |
| :--- | :--- | :--- | :--- |
| 10-23 19:34:01 (+0800) | `cbed9f8` | 造 `prompt is too long: %d tokens > %d maximum`，取 `tokens=(len(history)+3)/4`、`limit=1MiB/4`；收缩判定＝只保留最后一条消息 | 本地预算是**字节**却报 **token**，把客户端压缩决策建立在假数字上；只留最后一条会留下孤儿 `tool_result` |
| 10-23 19:47:02 (+0800) | `3530970` | 回退为纯字节文案（不含 token 数），收缩判定改为 tool-exchange aware：倒序扫描，保留 system 角色消息、末尾消息、以及其 `tool_result` 仍需配对的 `tool_use` 交换 | 分类只覆盖 Word 入站，M365 路由文案保持不变 |

两者同经 PR #368（merge `1524fdd`，2026-10-23）落地 [A]；时间戳与做法差异取自 `git show -s --date=raw`（epoch 差 781s；两笔同为 +0800，换算到任何时区差不变） 与两笔 diff [B]。

---

## 4. 终版方案

终态不是一个提交，而是三处职责各自收口（簇内最后一次相关改动 `f42f75b`，2026-11-02 [A]）。

### 4.1 可压缩 vs 固定部分超限（两条传输各一套信号）

全仓非测试代码里产出 `prompt is too long` 的只有 2 处 [A] `grep -rn "prompt is too long" internal --include="*.go" | grep -v _test`：

- agent 路径 `internal/proxy/agent_recovery.go:449-462` [C]

  - `too_large` 强制降为 **HTTP 400 + `invalid_request_error`**，注释写明原因「Claude Code replaces every 413 with its generic 32 MB attachment error, hiding the actual byte budget」

  - 仅当 `agent_size.go:895-897` 把各 Stage 裁到下限后仍超（`PromptTooLong != nil`）才合成 token 文案：`limitTok = LimitBytes/4`、`gap = (diff*11+39)/40 + 1`（`diff < 1` 置 1）

- word 路径 `internal/proxy/m365.go:228-232` 二选一 [C]

  - 可压缩 → `errWordHistoryCompactable`（`:95`，含 `prompt is too long` 与 `compact the conversation history`）

  - 固定部分超限 → `errM365PromptTooLarge`（`:93`，**不含** prompt-too-long 字样，避免诱导无效压缩）

  - 错误码映射 `internal/proxy/word.go:1119-1126` [C] → `word_history_too_large` / `word_request_too_large`，均 `reject(400, …)` 且不触达上游

### 4.2 摘要有效性

- `validSummaryReply` [C] `agent_compaction.go:224`：剥 `<analysis>` 后要求第一个 `<summary>` 块**闭合且非空**

- 门禁位置 [C] `agent_thread.go:2063-2069`：在记摘要证明之前、也在向客户端吐内容之前拒；空正文走 `ErrEmptyResponse`，其余走 `Kind: "summary_invalid"`，并 `turn.failed(maxSeq)` 且不自动重发

- 哈希对齐 [C] `normalizeSummary`（`:238`）原地解包标签 + `matchesRecordedSummary`（`:277`）前缀容忍

### 4.3 证据原子写

- 唯一写入口 `setConversationHistory`（`agent_thread_store.go:534`）[C]，调用方持 `store.mu`

- `matchesMicrocompact`（`:544`）[C] 逐条比 `Digest`，只有「`tool` 角色 + 内容等于清空标记 + `ClearedDigest` 命中 + 至少一处变化」才放行

- `Microcompact` / `MicrocompactConvHash` 两个字段进 `.agent_threads.state`，类型定义处注释「Only hashes are persisted」（`44af224` 引入）[B][C]

### 4.4 窗口与元数据

- `claude-notion.py:30` `DEFAULT_AUTO_COMPACT_WINDOW = "200000"`；`:580-592` 先剔除继承的 `CLAUDE_CODE_MAX_CONTEXT_TOKENS`，仅 Sol 注入 `1000000` [C]

- `claude-notion.py:2283-2287` 目录派生：`context_window = max_context_window = window`、`auto_compact_token_limit = int(window * 0.9)`、`effective_context_window_percent = 95` [C]

- `internal/proxy/agent_model.go:37-130` 用 `MaxInputTokens` + `Supports1M` 声明模型矩阵（Claude 系 200000/`false`，Sol 与 Fable 5.1 系 1000000/`true`）[C]

---

## 5. 防线

### 当轮实跑回执 [D]

- 环境与命令：`cd /Users/mac/Code/notion-code-bridge && go test ./internal/proxy -run 'TestAgentSummaryRequiresCompleteBlock|TestAgentBindingMicrocompact|TestAgentMicrocompactRequiresCurrentProof|TestWordCompactableHistoryOverflow|TestWordFixedPartOverflow|TestM365OversizeHistoryRejection|TestContextManagementMicrocompact' -count=1 -v`

- 结果：`go_test_exit=0`、`grep -c '^--- PASS'` = 20、`grep -c '^--- FAIL'` = 0、`ok notion-manager/internal/proxy 1.726s`

- 未覆盖边界：未跑全量 `go test ./...`；未跑需真实账号的 `TestLiveAgentCapacity`；未跑 `test_claude_notion.py` 等 Python 套件（本文件只声明 Go 侧当轮绿）

### 分层落点

| 层 | 文件与用例名（均当轮 `grep -n "^func Test"` 核对 [C]） | 断言什么 |
| :--- | :--- | :--- |
| L1 单元 | `agent_summary_validation_test.go:19 TestAgentSummaryRequiresCompleteBlock` | 进度叙述不算摘要 |
| L1 单元 | `word_history_recovery_test.go:71 TestWordCompactableHistoryOverflowReturnsPromptTooLong`、`:102 TestWordFixedPartOverflowIsExplicitNonCompactableRejection`、`:138 TestM365OversizeHistoryRejectionUnchanged`、`:149 TestWordPreSubmitRejectionsLogFixedClassWithoutSecrets` | 两类超限文案分离、M365 不受影响、埋点不含正文与令牌 |
| L2 状态机 | `agent_lifecycle_compat_test.go`（9 个 Test，含 `:98 TestAgentMicrocompactRequiresCurrentProof`、`:231 ...UnconfirmedFollowUpRecovery`、`:300 ...AcceptedToolTurnIsNotResubmitted`、`:333 ...AfterCorrectionWithoutReplay`、`:386 ...HistoryUpdatePreservesSystemIndicesAndRollback`） | 无当前证明即拒；恢复不重投不重放；回滚保索引 |
| L2 状态机 | `agent_context_microcompact_test.go`（8 个 Test，含 `:115 TestContextManagementMicrocompactRejectsToolCallForgery`、`:388 ...LegacyBlockProofUpgrade`） | 伪装成清空的调用改写被拒；旧记录只能升格不能放宽 |
| L3 预算/错误码 | `agent_size_test.go`（`e09c71a` +50 行；`72cf023` +84 / −4 —— 上一稿写 +88，取的是 `--stat` 一并计入删除行的变更总数）、`tools_schema_test.go`（5 个 Test [C]） | 100 个工具压缩后仍 158,301 B 契约一致；170,195 B 契约块明确 `too_large`（数字为 [E-doc] `docs/notion-agent-limits.md:47`，本人未复测） |
| L4 启动器 | `test_claude_notion.py:533-550`；`scripts/test_codex_perplexity.py:16 test_local_catalog_preserves_supported_bridge_models`、`:30 test_cc_switch_catalog_metadata` [C] | 1000000 / 700000 / 200000 / 25000 四组窗口优先级；目录 `context_window=1000000`、`auto_compact_token_limit=900000`、`effective=95`（后三者由 `eedddab` diff 写入 [B]） |
| L5 文档门禁 | `docs/notion-agent-limits.md:26-47` 对照表、`docs/pitfalls/01-context-compaction.md` 5 条 [C] | 把「预算 ≠ 窗口 ≠ HTTP body」写死，防下次又调 32 MB |
| L6 埋点 | `internal/proxy/word.go:1063` `[bridge:diag] request=%s route=word code=%s status=%d stage=pre_submit` [C] | 提交前拒绝可计数；固定 8 个 code，不含正文/工具/图片/账号/令牌（文案见 `docs/word-proxy.md:100` [E-doc]） |

测试资产体量：本簇 6 个核心测试文件共 **2,945 行**（1064 + 674 + 139 + 426 + 460 + 182）[C] `wc -l`。

> [!WARNING]
> 防线的两处已知退化：
> ① `agent_compaction_focus_test.go`（`c3007bd` 引入的 220 行 [B]）已被 `4251282`「docs,test: split bloated docs … clean up 36 fragmented test files」删除 [A] `git log --diff-filter=D`；
> ② `f42f75b` 属**同步放宽断言**（`Supports1M` 由 `m.OwnedBy != "upstream" || m.Supports1M || m.MaxInputTokens != 0` 改为 `... || !m.Supports1M || m.MaxInputTokens != 1000000` [B]），是配置追认而非新增防线。

---

## 6. 失效边界 + 可迁移性

### 仍然成立的风险

1. **1M 仍是声明真身，不是实测真身**。依据只有一次 15 轮实测：`909,640` `o200k_base` tokens 仍可 100% 背出第 1–11 轮原文，`1,026,600` tokens 时 `gpt6_1_sol` 触发滑动窗口淘汰 Turn 1、`claude55sonnet` 直接 `failed` [E-doc] `docs/perplexity-billing-and-limits.md:92,138`。`docs/user-guide.md:508` 自己补了「不是精确上限保证，也不代表此次重新完成了百万 token 压测」。

2. **收缩判定不预估摘要质量**。`wordHistoryShrinkable`（`m365.go:97-133` [C]）只回答「丢掉可丢部分后是否 ≤ 1 MiB」，不保证压缩后的摘要真能续上，客户端压完仍可能二次超限。

3. **agent 路径仍在合成 token 数**。链 D 因造数字被回退，但 `agent_recovery.go:455` 的 `LimitBytes/4` 换算至今保留 [C]，非 ASCII 场景偏差未量化 —— 同一簇内两套做法不一致。

4. **Hook 容忍有形状假设**。依赖 `\n----\n` 分隔与 ≤ 2048 字符 [C]；Hook 若把统计写进 `<summary>` 内部、或改分隔符即失效；`validSummaryReply` 只查第一个 `<summary>` 块。

5. **旧记录走不到捷径**。`Microcompact` 仅在 `ClientKey != ""` 时生成 [C]，历史 state 文件的 microcompact 清空一律判假，退回 re-base 或重建线程。

6. **簇的收尾是放宽而非加固**。最后两次改动（`c9888e9` PR #588、`f42f75b` PR #590，均 Refs #587 [A]）把 4 个 Word 模型并入 1M 目录并同步改断言；`git log --since=2026-11-02 -i --grep=compact --grep="context window"` 只回到这两条 [A]。

### 可迁移性标注

| 结论 | 换系统是否成立 | 成立到什么程度 |
| :--- | :--- | :--- |
| 超限必须先分类：可丢弃部分 vs 固定开销；固定开销超限时**不得**给出「压缩即可」的信号 | 成立 | 通用。任何有滑动窗口或长度预算的链路同构（推理网关、RAG 拼装、SQL 长度、消息体上限） |
| 状态与其证明必须同一写入口、原子更新，且证明在状态推进前不可变；恢复路径复用同一受限证明 | 成立 | 通用。等价于 checkpoint/WAL 的「记录与校验和同事务」，也适用于幂等消费去重 |
| 证明要绑定「不该变的维度」，只比会被合法改动弄脏的字段不够 | 成立 | 通用。本簇教训：内容哈希必须再绑调用身份与附件数，防合法形态掩盖非法改动 |
| 摘要有效性要在记录证据与对外交付**之前**判定 | 成立 | 通用。任何「先落库再校验」的流水线都会把无效产物固化成不可回退状态 |
| 用 400 而非 413 承载自定义预算 | 部分成立 | 绑 Claude Code 的具体行为（`docs/notion-agent-limits.md:64-66` 有 413/400 对照复测 [E-doc]）；换客户端必须重测 |
| 校验归一化必须与对端格式化严格对称 | 部分成立 | 协议双方非同一实现时是硬要求；同仓共享函数时可弱化为「共用同一函数」 |
| 具体数字 `40000 / 200000 / 20000 / 13000 / 170000 / 120000 / 80000 / 1MiB` | 不成立 | 全部绑 Notion / M365 / Claude Code 的上游与客户端实现，只作历史证据 |
| 「窗口 / 阈值 / 预算 / HTTP body 是四个数」这张口径表 | 成立 | 通用，是本簇最可复用的一张纸 |

---

## 时间线表

| 日期 | 短 SHA | PR / Issue | 这次修了什么 | 为什么还漏 |
| :--- | :--- | :--- | :--- | :--- |
| 2026-10-13 | `fea673e` | PR #40 / #13 | 首版：`/compact` 续接 re-base 到绑定线程，新增 `agent_compaction.go` 351 行与摘要指纹 | 只覆盖「摘要请求 → 续接」两拍，不含 auto-compact 与工具循环形态 |
| 2026-10-13 | `c3007bd` | PR #44 / #13 | `/compact <focus>`（≤4096 字节）前后缀严格指纹 | 指纹按整段指令逐版本快照，换 CC 版本即失配 |
| 2026-10-13 | `7efa067` | PR #47 / #13 | `usage_estimate.go` 160 行估 token；支持 2.1.296 auto-compact | 估出的值仍拿 `40000` 窗口比，越压越频繁 |
| 2026-10-13 | `8e511c4` | PR #48 / #28 #13 | 注入 default auto-compact window、Stage 2 尺寸截断 | `40000` 本身就是根因，当时无人质疑 |
| 2026-10-13 | `fcde4d4` | PR #52 | 支持工具后 `/compact`，跨 2.1.280 与 2.1.296 | 未管首轮 73KB `SessionStart` 撑爆 120 KB 预算 |
| 2026-10-13 | `690087a` | PR #54 / #13 #15 | 服务端压缩后补发协议上下文；接受工具循环中途 auto-compact | 补发只解决「被压缩丢弃」，没解决「一开始就超限」 |
| 2026-10-14 | `2ef6dab` | PR #92 / #91 #86 | `normalizeSummary` 原地解包 + Hook 尾巴容忍，修 `400 diverged` | 哈希对称了，但触发阈值仍是 7k，每轮都在压 |
| 2026-10-14 | `e09c71a` | PR #103 / #102 #84 | 窗口 `40000 → 200000`（180k 有效 / 167k 触发）；Stage 2 卸载历史 `LOCAL TOOL REQUESTS` | 170k/120k 提交预算与模型窗口被当成同一件事（#185 才暴露） |
| 2026-10-16 | `891946e` | PR #131 / #130 | Desktop 3P `modelSettings.autoCompactWindow=200000`，Sol 1M 元数据对齐 | 元数据是声明值非上游实测；`cd62aef` 的 413 路径文案仍未改 |
| 2026-10-16 | `131a373` | PR #144 / #140 | 稳定 `mid_conv_system` 哈希，瘦身 compact/recap/tool 提示词 | 瘦身属省字节，没改变「谁超限」的分类逻辑 |
| 2026-10-16 | `c5265ae` | PR #137 / #130 | 补 Desktop 侧写入 `modelSettings` | 与 `891946e` 同因落在两处，说明缺单一真身 |
| 2026-10-17 | `0c9ff91` | PR #191 | 压缩期保留工具参数 schema | 只保 schema，完整上下文源在重建时仍会丢（`4643a52` 接着修） |
| 2026-10-17 | `4643a52` | PR #192 | 压缩与重建期保留完整上下文源 | 源留住了，但续接判定仍不认原生 microcompact，线程被判 diverged |
| 2026-10-17 | `44af224` | PR #217 / #185 | 首次承认 microcompact：链不匹配时可用「仅清空 tool_result」的续接证明 | 证明刷新写在 `beginKeyed` 返回后的 `defer`，与历史更新分两次抢锁 |
| 2026-10-17 | `7730081` | PR #217 / #185 | 未确认回合恢复路径复用同一受限证明 | 只补了恢复分支，主路径原子性尚未收口 |
| 2026-10-17 | `a027967` | PR #217 / #185 | 抽 `setConversationHistory`，历史与证明同写、推进前不可变 | 收口 agent 路径；Word 路径的超限分类当时完全不存在 |
| 2026-10-17 | `0afc514` | PR #217 / #185 | 引入 Raw / Projected / Effective 三链强证明（`anthropic_context_history.go` +184） | 强证明只覆盖上下文编辑，工具 schema 压缩仍丢契约 |
| 2026-10-17 | `b56ecbe` | PR #217 / #185 | 拆分失败分类：空正文摘要报 `ErrEmptyResponse`，不再误报 `source_unavailable` | 只处理「无正文」，有正文但只有进度叙述的仍被当摘要 |
| 2026-10-17 | `208872c` | PR #217 / #185 | `validSummaryReply` 要求闭合非空 `<summary>`，否则 `summary_invalid` 且不记证明 | 门槛过宽，误伤未挂源附件的正常摘要轮 |
| 2026-10-18 | `34eec44` | PR #217 / #215 | 收窄为 `turn.currentSource() != nil` 才校验摘要；分级源读取 | 摘要有效性仍只判形状，不含语义是否可用 |
| 2026-10-18 | `e24c19b` | PR #217 / #215 | 保留完整摘要，修上一轮把摘要裁断的问题 | 裁剪与摘要两条链共用 fit 逻辑，边界靠用例逐个补 |
| 2026-10-19 | `f6ceb97` | PR #271 / #264 | 接受 Codex 侧 `replacement_history` 已压缩项，跳过切号前 `additional_tools` | 压缩产物在第二个客户端形态上又被判一次未知，形状校验按客户端各写一遍 |
| 2026-10-22 | `eedddab` | PR #338 / #336（引 #304 实测） | Perplexity GPT 目录 `200000 → 1000000`、`auto_compact 180000 → 900000`、补 `effective=95` | 用文档化的 909,640 / 1,026,600 单次实测回改保守值，真身仍在文档 |
| 2026-10-23 | `cbed9f8` | PR #368 / #365 | Word 路径首次区分「可压缩超限」与「固定部分超限」，加 8 类 pre_submit 埋点 | 伪造了 token 数字，且收缩判定只留最后一条消息（会留孤儿 `tool_result`） |
| 2026-10-23 | `3530970` | PR #368 / Issue #365 | 13m01s 后：回退纯字节文案 + tool-exchange aware 收缩 | 分类只覆盖 Word 入站，M365 路由文案保持不变 |
| 2026-11-02 | `c9888e9` | PR #588 / #587 | 4 个 Word 模型目录并入 1M（`agent_model.go` +29、`handler.go` +23） | 元数据靠目录声明，无上游窗口实测支撑 |
| 2026-11-02 | `f42f75b` | PR #590 / #587 | `TestWordGPTModelsListedWhenConfigured` 断言改为要求 `Supports1M` 与 `1000000` | 配置与断言同轮改，等于用测试追认配置，防线未增 |

时间线表的日期与时刻取 author date 的原始偏移（集合内混用 -0400 / -0700 / +0800 / +0000）[B]；UTC 归日口径与受影响字段见量化统计表。

PR 归属列先用 [A] `git log --ancestry-path --merges --grep="Merge pull request" <sha>..main | tail -1` 解析，再逐笔用 [E-gh] `gh api repos/<org>/<repo>/commits/<sha>/pulls` 交叉核对（该仓 commit message 括号里多为 Issue 号，不是 merge PR 号）：共核 28 笔 SHA（均 base=main），**仅一处纠正** —— `fcde4d4` 原标 PR #54 实为 **#52**（#54 只是把它携带进主干的下一次合并），其余逐笔一致；另 `ce9e8f0`（本表未列）承载 PR 为 **#405**、#404 是 Issue。落 PR 的合并时刻取 `merged_at`（UTC，不受作者时区影响）[E-gh]。`eedddab` 与 `34eec44` 的 Issue 号另取自 commit body 的 `Refs` 行 [B]。

---

## 量化统计（全部本人实跑，命令可复现）

| 指标 | 数值 | 取得方式与命令 |
| :--- | :--- | :--- |
| 簇相关提交（非 merge，按提交信息六词） | **41** | [A] `git log --no-merges -i --grep=compact --grep=compaction --grep=microcompact --grep="context window" --grep="auto-compact" --grep="1M context" --pretty=%H \| wc -l` |
| 仅按 compact/compaction/microcompact 三词 | 36 | [A] 同上去掉后三个 `--grep` |
| 含 merge 的 compact 提交 | 52 | [A] `git log --grep=compact -i --pretty=%h \| wc -l` |
| 触及文件 | **103**（66 `.go`、其中 32 `_test.go`；17 `.md`；9 `.py`；4 `.txt`；2 `.json`；各 1 的 `.yaml` / `.mod` / `.sum` / `.html` / `.gitignore`；分项 66+17+9+4+2+5 = 103） | [A][B] `git show --pretty=format: --name-only $(上述 41 个 SHA) \| grep -v ^$ \| sort -u`，再按扩展名计数 |
| 文件目录分布 | `internal/proxy` 66、`docs` 12、`scripts` 5、`internal/proxy/testdata` 4、`docs/site` 4、根目录 py 测试 3、其余 9 | [A] 同上，`sed 's\|/\[^/\]\*$\|\|' \| uniq -c` |
| 首修 → 终修跨度 | **20 天**（2026-10-13 → 2026-11-02） | [A] 上述列表首尾日期；差值由 `python3 -c datetime` 计算 |
| 同跨度（按 UTC 归日） | 仍 20 天：`c17ebf1` 2026-10-13T08:15:25Z → `f42f75b` 2026-11-02T01:49:40Z，精确 19d17h34m | [B] `git log --date=raw` + epoch 换算 UTC |
| 跨度的口径敏感点 | 剔掉 release 提交 `c17ebf1`、改以首版 `fea673e` 作首锚：实测 `fea673e` = 2026-10-13 12:23:04 -0700 = 2026-10-13T19:23:04Z，**不跨日**，UTC 归日仍 10-13 → 11-02 = **20 天**（上一稿写 19 天，按 #31 核证已纠正）；集合内真正跨日的 5 笔见文首 NOTE，均不影响首尾锚点 | [B] `fea673e` author offset 为 -0700 |
| 触及 `agent_compaction.go` | 21 个提交 | [A] `git log --no-merges --oneline -- internal/proxy/agent_compaction.go \| wc -l` |
| 触及 `agent_size.go` | 28 个提交 | [A] 同上换文件 |
| 触及 `anthropic_context*.go` + `agent_context_edit.go` | 8 个提交 | [A] 同上 |
| `claude-notion.py` 窗口相关改动 | 5 个提交 | [A] `git log --oneline -S "AUTO_COMPACT" -- claude-notion.py \| wc -l` |
| 返工密集峰值 | 2026-10-17 当日集合内 **10 笔**（`0c9ff91` 14:02:22、`4643a52` 14:09:23、`e28bb2e` 14:26:36、`44af224` 14:50:06、`67fddb0` 14:53:24、`7730081` 14:57:10、`a027967` 15:03:59、`3853001` 15:22:25（docs-only）、`0afc514` 16:09:41、`208872c` 18:01:15），首末跨 **3h58m53s**；均 -0400 原偏移，UTC 18:02:22Z → 22:01:15Z 同日成立。证据链主线取其中 5 笔：`44af224` 14:50 → `7730081` 14:57 → `a027967` 15:03 → `b56ecbe` 16:35 → `208872c` 18:01，跨 **3h11m09s**（`b56ecbe` 不命中六词 `--grep`，属同批 PR #217），同经 PR #217（merge `d46cf07`） | [B] `git show -s --date=raw` + epoch 换算 |
| 最短返工间隔 | **13m01s**（`cbed9f8` 19:34:01 → `3530970` 19:47:02，同 PR #368） | [B] `git show -s --date=raw`（epoch 差 781s；两笔同为 +0800，换算到任何时区差不变） |
| 锚点 Issue 存续时长 | #365 共 8 天；#404 共 1 天；#595 共 16 分钟 | [E-gh] `gh issue view --json createdAt,closedAt`（gh 返回为 UTC，与作者时区无关） |
| 核心测试文件行数 | 2,945 行 / 6 文件 | [C] `wc -l` 六个测试文件 |
| 防线实跑 | exit 0，20 PASS / 0 FAIL，1.726s | [D] 见第 5 节命令 |
| 明确未实测项 | 204200/204316/136100/136146、909640/1026600、158301/170195、48KB/73KB/31561 tokens 全部为 [E-doc]，仅引用仓内记录，本人未复测 | — |

---

## 一句话带走

把「太大」拆成「可压缩 / 固定超限 / 摘要无效」三种信号并各自选码，再用**同一个写入口**让状态与证明不可分割 —— 数字口径会随上游变，这两条结构不变。
