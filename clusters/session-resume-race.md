# session-resume-race · 中断、改稿、换号与恢复的竞态簇

> 素材仓：`notion-code-bridge`（全仓 789 commits，225 个 merge PR，实测 `git rev-list --count main` 与 `git log --grep="Merge pull request" --oneline | wc -l`）。
>
> 簇主链：2026-10-12 → 2026-10-19，17 个提交。
>
> 锚点 Issue：#3 #11 #17 #25 #29 #33 #59 #61 #94 #116 #132 #174 #264。
>
> 锚点 PR：#7 #12 #25 #29 #33 #49 #65 #66 #95 #118 #134 #178 #184 #268 #271（均经 `gh api commits/<sha>/pulls` 交叉核实）。
>
> 交叉参考：`docs/pitfalls/03-session-and-recovery.md` 第 11、12 行，`docs/agent-thread-recovery.md` 第 2 节。
>
> 数据口径标签：`[A]` `git log` 检索，`[B]` `git show` 逐提交核对，`[C]` 读源码文件与行号，`[D]` 本轮实跑命令，`[E]` 仅 Issue / 复盘文档记录且本轮未复测。
>
> 时间与行号口径（按主控 #15 / #17 补）：该仓提交时区混用 `-0700` 与 `-0400`，本文日期取 author date 并按提交自身时区归日。按 epoch 折算到 UTC 后，17 笔里有 5 笔跨日（`58badac` `1f77b31` `f053327` `f17e280` `d97ad3f`），UTC 归日分布是 1 / 6 / 4 / 1 / 1 / 2 / 2。`git show --date=short` 不吃 `TZ` 环境变量，归 UTC 必须取 `%at` epoch 再折算。
>
> 行号一律以 HEAD `678e919` 工作树为准，标 `[E]` 的 Issue 原文行号属提交态。

---

## 先说人话

用户中断、改字、换账号、断线恢复，这四件事撞在一起产生的竞态。17 个提交、跨 7 天才收住。

核心难点只有一句：「正在发送」这一个状态，其实混着三种完全不同的情况，出口不能只给两个。

## 1. 现象与背景

**系统在链路里的位置**

`notion-manager` 是一层协议反代：客户端（Claude Code / Codex CLI / OpenCode）发的是无状态 HTTP 请求，上游 Agent 线程是有状态会话（`createAgentThread` 建线程、`sendEventToAgentThread` 追加、`getThreadTranscript` 轮询）。

桥接层必须自己维护「客户端会话 → 上游线程 + 历史位置」的绑定，落盘在 `accounts/.agent_threads.state`。

持久化是原子写：先写 `.tmp` 再 `os.Rename`，权限 `0o600`（`internal/proxy/agent_thread_store.go:1060-1064`）。

**触发条件（四类，全部来自同一状态机）**

- 终端 `Ctrl+C` / `Esc`：socket 取消发生在首个 SSE ping 之前（`docs/agent-thread-recovery.md:58`）

- 改稿重发：客户端把旧问题与新问题合并成一条 `user` 消息

- 冷恢复：`claude --resume` 以未回答 `user` 结尾的会话续接，客户端注入合成消息对

- 换号与换模型：配额 failover，或 Codex 原生 GPT 中途切到网关注册模型

**影响半径（issue 现场实测数字）**

| 场景 | 客户端可见报错 | 量化 |
| :--- | :--- | :--- |
| 首轮 `submitting` 撤回改字 | `502 [bridge:pending]` | 卡 70–180 s（Issue #59） |
| 工具轮中断后输入 `继续` | `400 [bridge:diverged]` | 线程 `7059c37e` 连吃 3 次 180 s（Issue #94） |
| 标题辅助请求半途断开 | `409 [bridge:pending]` | 开场连报 10 次，`attempt 4/10`（Issue #61） |
| 原生 GPT 会话切模型 | `400 [bridge:too_large]` | 连续 4 次，634,701 / 721,401 B 撞 170,000 B 预算（Issue #264） |

上表四行时长与次数均为 `[E]`（Issue #59 / #94 / #61 / #264 正文现场记录），本轮只核对了代码位置与预算常量，未复现这些耗时。

**为什么这是一簇而不是四个 bug**

`beginKeyed` 在同一个入口判四件事：是不是延续、是不是编辑、是不是重放、是不是换号接管。

任何一条判据写窄就报 `diverged` 把会话卡死，写宽就把两轮回复串成一条或重复投递一次。

---

## 2. 首版方案

`709599d` · 2026-10-12 · PR #7（Issue #3）· `feat(proxy): resume one Notion Agent thread per client conversation`

体量：10 files changed, 1,290 insertions(+), 51 deletions(-)。

核心文件与新增行数（`git show --stat 709599d`）：

- `internal/proxy/agent_thread_store.go` +537（绑定表与状态机）

- `internal/proxy/agent_thread.go` +273

- `internal/proxy/agent_thread_resume_test.go` +429（fake 上游服务）

当时的思路（与 Issue #3 验收条款一一对应）：

1. 以真实 `metadata.user_id.session_id` 为稳定身份，持久化 thread / 账号 / 工作区 / 消息哈希链

2. 后续轮次只 `sendEventToAgentThread` 追加新增 `user` / `tool` 消息

3. 只读比上一轮序号更新的实体，避免历史回答混入当轮

4. 超时与相同请求重试先探测转录，已完成则回放，不重复建 chat

5. 编辑 / 回滚 / 压缩 / 换账号 → 新建带完整历史的 thread 并写日志说明原因

6. 开关 `proxy.agent_thread_resume`，默认开，`AGENT_THREAD_RESUME=false` 关闭

**首版当场被打回的两处硬伤**

- 追加接口的请求形态来自社区实现 `nmt3325/notion-ai-mcp`，仓库内无抓包，未真实验证

- 真实第二轮 HTTP 502：`getThreadTranscript` 会返回 `kind:"status", sequence:26.5`，而 `agentTranscriptEntity.Sequence` 是 `int`，整页解码报 `cannot unmarshal number 26.5`

补刀提交：`58badac` · 2026-10-12 · PR #7，新增 `internal/proxy/agent_seq.go`（`agentSeq` float64 自定义 `UnmarshalJSON`，接受整数 / 小数 / 数字字符串 / null），6 files changed, 228 insertions(+), 18 deletions(-)。

---

## 3. 失败模式

### 3.1 把「续接被拒」翻译成「静默新建」

`709599d` 的兜底路径在追加 4xx 时回退新 thread。

确定性反例（Issue #11 首条评论）：同 `clientKey` 首轮完成后第二轮 `rejectSend=400`，实测 `creates=2, sends=0`，拒绝被转换成成功。

红灯命令：`go test ./internal/proxy -run TestLocalBoundThreadDoesNotForkOn400 -v -count=1`。

### 3.2 收紧过头，正常改字流也被拒

`1f77b31`（PR #12，2026-10-12）删掉 keyed 路径的 ephemeral / untracked 分支，规则改成「首条消息不同 → 明确 `diverged`，绑定保留」，先跑红 6 个用例再转绿，含 helper 与 main 并发 20 次任意顺序仍只 1 个 thread。

代价立刻显形：`Ctrl+C` 后编辑当前轮是 Claude Code 的正常流，也被判成分叉（Issue #29 原话：`although this is a normal Claude Code flow`）。

### 3.3 中断许可可以迁移与复用

`9d0a79e`（PR #29，2026-10-13，10 files, 951 insertions）允许同线程排空旧回复后发 `CORRECTION`，但许可归属与消费没管住：上传回滚后上一轮还能拿它续写，重放会把 `Turns` 记多。

`950f473`（同 PR，2026-10-13，6 files, 323 insertions）把许可绑到「一个消息意图」，成功恢复即消费，重放不计数。

### 3.4 未落地的发送被当成可能落地，于是死等

`sendEventToAgentThread` 未返回就 `Ctrl+C`，`rec.State` 停在 `submitting`，而 correction 循环的退出条件要求 `done == true` 或 `err != nil`。

远端根本没收到，`session.status` 恒为 `idle` 且无新实体，两个条件永不成立，代理以 100 ms 间隔死轮询到上游 504 / 180 s（循环真身现见 `internal/proxy/agent_thread.go:1799-1877`）。

根因定位见 Issue #59 正文，引用的是当时的提交态行号（非 HEAD）：`internal/proxy/agent_binding.go:265`、`agent_thread.go:512-546`、`agent_edit.go:114-121`（`[E]`）。

补充一条口径提醒：Issue 里的 180 s 是当时部署的 `timeouts.inference_timeout` 现场值，仓内默认实为 600 s（`internal/proxy/config.go:169`，`[C]`），两者不能混用。

### 3.5 客户端会自己造历史尾巴

`claude --resume` 恢复未回答会话时插入 `[assistant: "No response requested.", user: "Continue from where you left off."]`。

原 `interruptedAgentEdit` / `lostReplyReplaced` 只接受「纯单条用户尾」，合成对使尾部形状不符，落入 `diverged`。

### 3.6 工具轮不留锚点

`setAgentEditableTurn` 原先只在末条是纯 `user` 时写 `EditPrefixHash`，末条是 `tool`（`tool_result` 回传）时清空并返回。

现场取证（Issue #94）：`state: "submitted"`、`conv_len: 16`、`turn_start: 15`、`edit_prefix_len: 3`、`edit_prefix_hash: ""`，新请求把 `conv_len` 推到 18，必然 `400 [bridge:diverged]` 且会话永久卡死。

### 3.7 共享 session_id 的辅助请求抢绑定

四类辅助请求在同一 `clientKey` 上轮流出手：

- 标题生成半途放弃（#61）

- away recap 复用主会话身份（#25）

- `AgentSummary` 每 30 s 一次（Issue #61 评论：阻塞线程锁长达 60 s，连续 11 次报错）

- Claude Code 2.1.303 改了 `toolUseSummaryGenerator` 文案后又漏一次（`docs/pitfalls/03` 第 49 项）

### 3.8 换号留下的双记录

配额 failover 后同一 `clientKey` 在两个账号下各有一条记录，旧号记录还停在 `submitting`。

`c3f217f`（PR #134，2026-10-16，`internal/proxy/agent_binding.go` +23）用 `supersededByOtherAccountLocked` 判「新号历史更长且哈希对得上」或「新号更新时间更晚」，才让旧记录取代（`internal/proxy/agent_binding.go:842-858`）。

### 3.9 被否决的替代方案（含否决理由）

| 备选方案 | 否决理由与出处 |
| :--- | :--- |
| 首条不同即认定辅助请求，走一次性 thread | `tools=0` 不等于 helper，会把用户改过的会话静默并到临时 thread（Issue #11 审查第 1 轮 P1） |
| 辅助推理同线程串行写入主上下文 | 无真实结构证据即写主线程会污染主上下文，宁可明确拒绝（Issue #11 第 2 轮修复说明） |
| transcript `limit` 由 100 扩到 3200 代替分页链 | 真实只读证据证明 `limit` 不是 entity 上限（单页 762 patches 仍 `has_more_backward:false`），扩页已撤回（Issue #17，2026-10-13 07:02 评论） |
| 放宽 `validFollowUp` 接受非 `assistant` 槽位 | 会让真实的历史篡改一并过关，#94 选择补锚点而非放宽判定 |
| `Ctrl+C` 后一律加 `CORRECTION` 头重发 | 未落地的轮上游从未收到，加头反而让模型以为存在前轮，故 `prepareCorrection(maxSeq, false)` 保持 `agentModeNew` 且不加头（`internal/proxy/agent_edit.go:220,243-249`） |
| 中断后直接回滚绑定另建新线程 | 破坏「一个终端会话 = 一个上游线程」目标，且丢历史引用能力（Issue #11 验收第 1 条） |

---

## 4. 终版方案

主链收在两个提交：`d97ad3f`（PR #66，2026-10-13，7 files, 411 insertions）定「未确认发送 + 合成尾巴」判据，`b1e5fa1`（PR #95，2026-10-14，5 files, 283 insertions）把同一套判据铺到 `tool_result` 轮并给轮询加独立超时。

跨模型与跨号续接的外沿收在 `fc3b385`（PR #268）+ `f6ceb97`（PR #271），均 2026-10-19，同指 Issue #264。

改法要点（行号可当轮读回，HEAD `678e919`）：

1. **锚点驱动而非文案驱动**：`editableAnchor`（`internal/proxy/agent_edit.go:102-125`）先用 `EditPrefixHash` 再用 `ConvHash` 定位可编辑前缀，`editableReplacementTail`（`agent_edit.go:28-41`）只允许「纯用户消息 + 合成助手」尾

2. **三态区分未确认发送**：`correctionSendUnconfirmed`（`agent_edit.go:287`）、`unconfirmedSubmit`（`agent_edit.go:308`）、`unconfirmedFirstTurn`（`agent_edit.go:317`），配 3 s 宽限 `agentUnconfirmedGrace`（`internal/proxy/agent_recovery.go:87`，用在 `agent_thread.go:1814` 与 `agent_thread.go:1856`）

3. **迟落地不重复投递**：宽限窗内一律回 `correction_pending` 要求客户端原样重试那一次（`agent_thread.go:1855-1861`），转录证明已接收时升级为 correction 排空（`promoteLateAcceptedToCorrection`，`agent_edit.go:170`，调用点 `agent_thread.go:1782`）

4. **权限一次性 + 幂等键**：`ClientInterrupted` 在 `prepareCorrection` 内置回 `false`（`agent_edit.go:240`），`ClientMessageID` 由 `threadID|correct|count|convHash` 确定性派生（`agent_edit.go:270`），重放不增 `Turns`

5. **工具轮也留锚点**：`setAgentEditableTurn` 新增 `last.Role == "tool"` 分支，把前缀推到 `len(ns)` 并记哈希（`agent_edit.go:95-99`）

6. **合成尾巴剥离不动哈希链**：`stripSyntheticResumeMessages`（`agent_edit.go:43-77`）在四处调用（`agent_thread.go:1005,1022,1076` 与 `agent_binding.go:296`），常量是 `syntheticResumePrompt` / `syntheticResumeReply`（`agent_edit.go:16-17`）

7. **换号与换模型不 fork**：`supersededByOtherAccountLocked`（`agent_binding.go:842-858`）+ 历史命名空间工具兜底别名 `resolveHistoricalOpenAIToolAlias`（`internal/proxy/openai.go:522`，调用点 `3200` / `3226`）

8. **报错分类跟着演进**：`rejected` 从 #116 一刀切可重试收敛为按底层 HTTP 状态判定（401 / 403 不重试），现见 `agent_recovery.go:445-446`

---

## 5. 防线

### 5.1 单测层（确定性 fake 上游，先红后绿）

| 测试文件 | 用例数 | 钉死的不变量 |
| :--- | :--- | :--- |
| `internal/proxy/agent_edit_resume_test.go` | 14 | 改字只回新内容、合成尾、grace 后恢复 |
| `internal/proxy/agent_edit_test.go` | 11 | 中断许可消费、重放不增 turns |
| `internal/proxy/agent_seq_test.go` | 5 | 小数序号解码与旧整数 state 兼容 |
| `internal/proxy/agent_title_test.go` | 12 | 被放弃辅助不 wedge 主会话、recap 独立绑定 |
| `internal/proxy/agent_poll_test.go` | 7 | 挂死 poll 有界、H2 transport 换池 |
| `internal/proxy/cloud_agent_test.go` | 5 | `interrupted` 单独上报、同线程续跑、旧结果冻结 |
| `internal/proxy/agent_recovery_test.go` | 3 | `submitted` 丢回复后与新提问收敛（`:1314` / `:1329`），该文件共 35 个用例 |

具名关键用例（可直接当追问的标准反例集）：

- `TestAgentInterruptedEditThenClaudeResumeSyntheticMessages`（`agent_edit_resume_test.go:602`）

- `TestAgentInterruptedEditUnconfirmedCorrectionRecoversAfterGrace`（`agent_edit_resume_test.go:890`）

- `TestAgentInterruptedEditAckLostThenRestartNoDuplicate`（`agent_edit_resume_test.go:222`）

- `TestAgentInterruptedToolResultLegacyEmptyEditPrefixHash`（`agent_edit_resume_test.go:763`）

- `TestAgentReplayCompletedTurnDoesNotGrowTurns`（`agent_edit_test.go:274`）

- `TestAgentBindingAbandonedHelperDoesNotWedgeMain`（`agent_title_test.go:314`）

- `TestAgentCloudInterruptedResume`（`cloud_agent_test.go:200`）

### 5.2 本轮实测命令与结果（全部 exit 0）

```bash
cd /Users/mac/Code/notion-code-bridge
go version
go test ./internal/proxy -run "TestAgentInterrupted|TestAgentEdit|TestAgentThread|TestAgentSeq|TestAgentCloudInterrupted|TestAgentTitle" -count=1
go test -race ./internal/proxy -run "TestAgentInterrupted|TestAgentEdit|TestAgentTitle|TestHedgedPoll" -count=1
go test ./internal/proxy -list "TestAgentInterrupted|TestAgentEdit|TestAgentThread|TestAgentSeq|TestAgentCloudInterrupted|TestAgentTitle" | grep -c "^Test"
```

实测输出（go1.26.5 darwin/arm64）：

- 非 race 全量匹配：`ok notion-manager/internal/proxy 4.852s`

- `-race`：`ok notion-manager/internal/proxy 4.354s`

- 匹配测试数：57

- 7 个具名回归 `-v` 逐条 `--- PASS`，最短 0.00 s，最长 0.26 s，整批 `ok notion-manager/internal/proxy 1.474s`（与 §5.1 列的 7 条用例一致）

仓库文档口径的验证入口在 `AGENT_THREAD.md:57`：`go test ./internal/proxy -run TestAgent -count=1`。

### 5.3 埋点与门禁落在哪层

- **回合级计时埋点**：`[agent-turn-trace]` 输出 `total_ms / submit_ms / poll_ms / polls / compacted / retries / err`

- **实测样本**（Issue #264 收尾记录）：`total_ms=44308 submit_ms=13992 poll_ms=30303 polls=17 compacted=false retries=0`

- **恢复语义的可机检出口**：`x-should-retry` 头统一在 `agent_recovery.go:517` 写，字段注释 `agent_recovery.go:354` 明确「true 仅代表同一请求可恢复」

- **持久化原子性**：`.tmp` + `Rename`，不存在半写 state 文件

- **跨渠道同构复制**：Word 渠道复用同一套「保留提交前绑定」判据，`899f3e4`（2026-11-01，Issue #570）新增 `word_continuation_test.go` +308 行

---

## 6. 失效边界 + 可迁移性标注

### 6.1 现在仍会失效的地方

1. **宽限是拍下来的常数**：`agentUnconfirmedGrace = 3 * time.Second`（`agent_recovery.go:87`），跨境抖动让迟落地超过 3 s 时仍可能出现两份回复，代码只保证窗口内不重排

2. **首轮在途判据偏窄**：`lostReplyReplacedAt` 要求 `Turns == 0 && Prev == nil && !PendingFollowUp`（`agent_edit.go:159`），同 `clientKey` 的并发子代理会被误判，`docs/pitfalls/03` 第 45 项实测表现为死等 28.4 s 后因 `rec.RootHash != conv[1]` 报 `diverged`

3. **合成尾剥离靠固定文案**：`syntheticResumePrompt` / `syntheticResumeReply`（`agent_edit.go:16-17`）是字面匹配，客户端改措辞即失效，同类文案漂移已发生两次（2.1.280 → 2.1.303）

4. **存量脏 state 需专用兼容分支**：`edit_prefix_hash` 为空的落盘记录只能靠 `TestAgentInterruptedToolResultLegacyEmptyEditPrefixHash` 这类分支兜住，不做全量回填

5. **远端未回归**：Issue #264 第 5 节明确 Mode 2（CC Switch + 远端 NewAPI）留待夜间批量部署，本簇终版验收只在本地 `127.0.0.1:18081`（`[E]`）

6. **文档记号与真身不符**：`docs/pitfalls/03-session-and-recovery.md:12` 写 `unacceptedHelperSuperseded`，全仓 Go 源码 `grep -rn "unacceptedHelperSuperseded" --include='*.go'` 零命中，真身是 `unacceptedTurnSuperseded`（`agent_binding.go:1177`）+ `rebindCandidate`（`agent_binding.go:1106`）

### 6.2 可迁移性（换系统是否成立）

| 结论 | 成立程度 | 换系统的等价物 |
| :--- | :--- | :--- |
| 三态区分：未发送 / 已发送未确认 / 已接收但回复丢失 | 完全成立 | MQ 的 publish 未 ack、消费已提交但回执丢 |
| 幂等键由业务前缀哈希确定性派生 | 完全成立 | 去重键用 `order_id + attempt_kind` 而非随机 UUID |
| 有界宽限之后才判「不存在」 | 完全成立 | 重连后的 grace window，窗口内只允许原样重试 |
| 排空旧结果但不投递，再发新意图 | 完全成立 | 有序消费里跳过 stale 事件、只推进 offset |
| 已中断结果冻结在原序号防后续污染 | 完全成立 | offset 提交点与结果版本绑定（PR #33 原设计） |
| 客户端会伪造历史尾巴 | 成立，但要泛化为「客户端可控输入皆不可信」 | 回调里客户端自带的 `X-Request-Id` 可能是重试壳 |
| 170,000 B 预算、3 s / 15 s / 180 s 这些数值 | 不迁移 | 纯上游特性，换系统必须重新量 |
| `stop_reason=interrupted`、`<system-reminder>` 字段名 | 不迁移 | 具体协议字段，属业务细节 |

**一句话可迁移结论**

只要「服务端有状态 + 客户端可重放任意前缀历史 + 中间层看不到 socket 取消」三条同时成立，这个簇的修法换系统仍然成立。

---

## 时间线（17 个提交，日期按提交自身偏移归日，5 笔按 UTC 会跨日）

| 日期 | 短SHA | PR/Issue | 这次修了什么 | 为什么还漏 |
| :--- | :--- | :--- | :--- | :--- |
| 2026-10-12 | `709599d` | #7 / #3 | 线程绑定 + 仅追加增量 | 追加协议未抓包，4xx 静默新建 |
| 2026-10-12 | `58badac` | #7 / #3 | `agentSeq` 兼容小数序号 | 修了协议，没修绑定语义 |
| 2026-10-12 | `1f77b31` | #12 / #11 | 已有绑定不再 create，helper 同线程接管 | 判据过严，正常改字也被拒 |
| 2026-10-13 | `6d399cc` | #25 / #25 | away recap 走独立辅助绑定 | 只认观察到的原文措辞 |
| 2026-10-13 | `9d0a79e` | #29 / #29 | 同线程排空旧回复后改字重发 | 未覆盖 `submitting` 未落地 |
| 2026-10-13 | `950f473` | #29 / #29 | 中断许可单次消费、重放幂等 | 还没有宽限期，迟落地会双份 |
| 2026-10-13 | `f053327` | #49 / #17 | `submitted` 丢回复后收敛新提问 | 只管 `submitted`，`submitting` 仍死循环 |
| 2026-10-13 | `037f426` | #33 / #33 | UI 停止的云端轮按 `interrupted` 放行同线程 | 只覆盖 `/v1/cloud-agent` 通道 |
| 2026-10-13 | `f17e280` | #65 / #61 | 被放弃标题辅助不再 wedge 主会话 409 | 只认「未持锁 + 1 消息无工具」形态 |
| 2026-10-13 | `d97ad3f` | #66 / #59 | 3 s 宽限放行未落地重发，剥合成尾 | `tool_result` 轮锚点仍为空 |
| 2026-10-14 | `b1e5fa1` | #95 / #94 | 工具轮补锚点，单次 poll 独立 15 s 超时 | 存量空锚点 state 需另加兼容分支 |
| 2026-10-15 | `5c5404f` | #118 / #116 | `CORRECTION` 头保留 `<system-reminder>`，`rejected` 可重试 | 文案仍硬编码，2.1.303 后再漏 |
| 2026-10-16 | `c3f217f` | #134 / #132 | 零重启换号热切 + 跨账号取代判定 | 双账号记录并存依赖哈希对得上 |
| 2026-10-17 | `f5eb650` | #178 / #174 | 审计打包修 19 项（线程、绑定、配额、守卫） | 簇内仍有边缘未覆盖 |
| 2026-10-17 | `d798fd8` | #184 / #174 | 对账工具轮附件计数与编辑边界 | 附件偏移是锚点判据的隐藏维度 |
| 2026-10-19 | `fc3b385` | #268 / #264 | 原生 GPT 切模型：历史工具兜底别名 + 预算兜底 | 未处理 `compaction` 项 |
| 2026-10-19 | `f6ceb97` | #271 / #264 | 接受 `replacement_history`，跳过切换前 `additional_tools` | Mode 2 远端未回归 |

---

## 量化统计（全部由本轮实跑命令得到）

| 指标 | 数值 | 命令口径 |
| :--- | :--- | :--- |
| 簇内提交数 | 17 | 时间线表逐条 `git show -s` |
| 涉及文件数 | 59 | 17 个提交 `--name-only` 去重 |
| 非测试 Go 文件 | 28 | `grep '\.go$'` 去掉 `_test.go` |
| 测试文件 | 18 | `grep '_test\.go$'` |
| 文档文件 | 4 | `grep '\.md$'` |
| 新增行 | 7,152 | 17 个提交 `--numstat` 求和 |
| 删除行 | 573 | 同上 |
| 首修到终修跨度 | 7 个日历天 / 158 小时 | 2026-10-12 → 2026-10-19，author 与 UTC 两种归日首末日均相同，但中间 5 笔按 UTC 跨日 |
| 关联 Issue | 13 | #3 #11 #17 #25 #29 #33 #59 #61 #94 #116 #132 #174 #264 |
| 关联 PR | 15 | #7 #12 #25 #29 #33 #49 #65 #66 #95 #118 #134 #178 #184 #268 #271 |
| 全仓 `diverged` 命中提交 | 6 | `git log --grep="diverged" -i --oneline \| wc -l` |
| 全仓 `pending` 命中提交 | 9 | `git log --grep="pending" -i --oneline \| wc -l` |
| 当前钉死该簇的测试数 | 57 | `go test ./internal/proxy -list "<簇过滤器>"` |

余波（不计入主链统计）：`899f3e4`（2026-11-01，Issue #570）仍在修「提交前绑定被 120 s 缓冲首字超时清掉」，说明该状态机的失败面会随新接入渠道继续外扩。

---

## 数字出处对账（按规则 3 逐条标口径）

| 数字 | 口径 | 取得方式 |
| :--- | :--- | :--- |
| 789 commits / 225 merge PR | `[A]` | `git rev-list --count main`、`git log --grep="Merge pull request" --oneline \| wc -l` |
| 17 提交 / 59 文件 / 28·18·4 分类 | `[B]` | 17 个 SHA 的 `git show --name-only` 去重后 `grep` 计数 |
| 7,152 新增 / 573 删除 / 跨度 7 天 | `[B]` | 同一 SHA 列表的 `--numstat` 求和、`git show -s --date=short` |
| 每提交文件数与行数（+1,290/+228/+265/+951/+323/+209/+79/+411/+283/+157/+122/+53） | `[B]` | 逐条 `git show --stat <sha>` 原样读回 |
| 全部 `文件:行` 引用 | `[C]` | `grep -n` + `awk` 定点读当前 HEAD 源文件 |
| `agentUnconfirmedGrace=3s`、`agentPollAttemptTimeout=15s`、`agentSubmitAttemptTimeout=25s` | `[C]` | `internal/proxy/agent_recovery.go:87,94,95` |
| `170000` / `120000` 字节预算 | `[C]` | `internal/proxy/agent_size.go:25-26` |
| state 文件 `.tmp`+`Rename`+`0o600` | `[C]` | `internal/proxy/agent_thread_store.go:1060-1064` |
| `unacceptedHelperSuperseded` 全仓零命中 | `[C]` | `grep -rn ... --include='*.go' internal/` 无输出 |
| 57 个测试 / `ok 4.852s` / `-race ok 4.354s` / 7 条具名 PASS `ok 1.474s` | `[D]` | 本轮 `go test -list`、`go test -count=1`、`go test -race`、`-v` 实跑，exit 0 |
| UTC 归日与 158 小时时间戳差 | `[B]` | `git show -s --pretty=%at` 取 epoch 后 `date -u -r` 折算，未用 `--date=short` |
| 卡 70–180 s、3 次 180 s、10 次 409、连续 4 次 `too_large` | `[E]` | Issue #59 / #94 / #61 / #264 正文，本轮未复现 |
| `creates=2, sends=0`、并发 20 次、锁等 60 s、28.4 s | `[E]` | Issue #11 / #61 / pitfalls 第 45 项记录 |
| 977,986 tokens、2,477,477 B、`total_ms=44308`、`polls=17` | `[E]` | Issue #264 收尾评论的实测日志，本轮未重放 |
| `limit` 100→3200 撤回、单页 762 patches、32 页/20000 patches | `[E]` | Issue #17 评论（真实只读取证由当时的审查方完成） |
| 6 个 `diverged` / 9 个 `pending` 命中提交 | `[A]` | `git log --grep=<词> -i --oneline \| wc -l` |
| 关联 Issue 13 个、PR 15 个 | `[A]`+`[D]` | 由本簇 SHA 列表逐个跑 `gh api repos/<org>/<repo>/commits/<sha>/pulls` 核实，与 merge commit 交叉比对 |

- 时间与行号口径段已按核证反馈改写：原文写「TZ=UTC git show --date=short 后归日不变」属方法错（`--date=short` 不吃 TZ），改为 epoch 折算并披露 5 笔跨日与 UTC 分布 1/6/4/1/1/2/2
- 具名回归 `-v` 实跑条数从 6 条补齐为 §5.1 列出的 7 条，7 PASS / exit 0 / `ok 1.474s`
- PR 归因改用 `gh api commits/<sha>/pulls` 为权威口径（该仓 `--merges --ancestry-path | tail` 对 squash 合入会误判）

- `f6ceb97` 原标 PR #268，实为 **PR #271**（merge `2a22ea1`，分支 `issue-264-compaction-item`）

- `git merge-base --is-ancestor f6ceb97 2febe49` 返回 exit 1，证实它不在 PR #268 里，`fc3b385` 仍属 PR #268

- 该仓 commit message 括号里的编号多为 Issue 号，本簇已全部改走 gh api 与 merge commit 双口径

---

## 出题钩子（本簇高区分度追问）

1. 为什么「未确认」不能直接判「不存在」，3 秒宽限的失效条件是什么

2. `stripSyntheticResumeMessages` 为什么必须在校验之前执行，且不能改动原始哈希链

3. 工具轮（末条是 `tool`）为什么天然没有可编辑锚点，补锚点与放宽 `validFollowUp` 哪个更安全

4. 换号后同 `clientKey` 双记录并存时，用什么证据判定旧记录被取代，为什么单看 `UpdatedAt` 不够

5. 排空旧回复但不投递时，如何保证「一次意图 = 一次上游发送」的计数不被重放污染
