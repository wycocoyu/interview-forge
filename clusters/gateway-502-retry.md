# gateway-502-retry · 上游 502 穿透下的退避、幂等与埋点

素材仓：`/Users/mac/Code/notion-code-bridge`（只读），语料锚点 Issue/PR：#663 #664 #665 #616 #619 #123 #124。

一句话结论：这一簇真正难的从来不是「让 502 重试成功」，而是给每一次重试贴上「这次重放是否安全」的标签；退避时长是可以拍的，幂等判据必须是从上游提交语义里推出来的。

---

## 先说人话

一个 502 错误追到底的故事：上游容器重启时有 41 秒完全连不上，客户端只等 15 秒就放弃，还把原始错误页甩给用户。

前后修了 19 次才收口。最狠的一刀是把上一刀的修复直接回滚了：为了让重发能接上同一次对话而保留绑定，结果续接率 100%、答案稳定错。

## 1. 现象与背景

**系统在链路里的位置**（五跳，故障出在第 2 跳）：

```
Codex CLI / Codex Desktop / Claude Code / Magpie
   ↓ HTTPS (HTTP/2)
云端前置 Nginx
   ↓ proxy_pass 127.0.0.1:13001
NewAPI 网关容器
   ↓
notion-code-bridge（Go proxy，:18083 蓝 / :18085 绿）
   ↓
Notion / M365 上游
```

**触发条件**（实测于 2026-11-06 现场，`docs/evidence/issue-663-gateway-502-diagnosis-20261106.md:29-45`）：

- 服务器时间 23:25:07 网关容器收到停机信号，未在 Docker 默认 10 秒等待期内释放资源，被 dockerd 发 SIGKILL 强杀（`exitStatus 137`）。
- 新容器拉起 + 建连初始化耗时约 **41 秒**，形成 upstream 空窗；Nginx 在此期间捕获 `recv() failed (104: Connection reset by peer)` 与 `connect() failed (111: Connection refused)`。
- 官方 Codex 客户端二进制内置 **5 次快速重试**（界面显示 `正在重新连接 5/5`），间隔约 1~3 秒递增，退避总窗口仅约 **15 秒**，在 41 秒空窗完成前就耗尽次数并抛原生 HTML 502 页面中断。

**影响半径**：Mode 2 直连云端公网网关的全部 Codex / Magpie 请求，重启窗口内命中率接近 100%。排除项：当时生产部署工作流并未在运行（上一轮 23:07 因海外 Runner 连 SSH 超时中断），排除了部署并发冲突。

**故障留痕的量化对照**（同一份 Loki 结构化日志，终版方案上线后采到的两条）：

| 记录 | status | upstream_addr | upstream_response_time | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| 探针 `/test-probe-502` 2026-11-06 23:43:14 | 502 | 空 | 空 | 埋点链本身可用，`request_time 0.000` |
| 真实 Codex Desktop 2026-11-07 00:11:04 | 502 | `127.0.0.1:13001` | **47.923s** | `POST /v1/responses HTTP/2.0`，比空窗估算的 41s 还长 6.9s |

第二条是这一簇最关键的数字：真实 502 不是「瞬间拒绝」，而是 upstream 挂了近 48 秒才回失败。任何低于 48 秒的客户端退避窗口都必然穿透。

出处分层：上表两条 JSON 依次来自证据件 `:88-99`（探针）与 `:114-115`（生产真实 502，含 `upstream_response_time: "47.923"`）；§1 前面的 41 秒、`exitStatus 137`、15 秒三条出自同件 `:29-45`。

---

## 2. 首版方案

首版思路是「在 Bridge 内部替客户端兜住」，全部落在 Go 代理层，不碰客户端也不碰网关。

| SHA | 日期 | Issue / PR | 当时思路 |
| :--- | :--- | :--- | :--- |
| `1f77b31` | 2026-10-12 | #11 / PR #12 | 首轮失败改为线程内原位重试，不新建会话（幂等雏形） |
| `b21c428` | 2026-10-14 | #96 / PR #97 | 重建时换 HTTP/2 transport、恢复过期 `correction_pending`、重试瞬时文件上传 |
| `0eac81a` | 2026-10-15 | **#123 / PR #124** | 统一 auto-retry + self-heal 瞬时 502/504/5xx/网络/超时 与 `UserValidationError` |
| `34247fc` | 2026-10-15 | #123 / PR #126 | 终端可见重试轨迹 `[bridge:auto-retry] recovered after N auto-retry step(s)` |

`0eac81a` 是这一簇的原点，改动量 `5 files changed, 328 insertions(+), 17 deletions(-)`，一次性定了三条规矩（现状位置见 §5）：

- **预算**：`agentSubmitMaxAttempts` 由 3 提到 5，新增 `agentSubmitRetryDelay = 1s`、`agentUploadMaxAttempts = 3`、`agentInferenceMaxAttempts = 5`、`agentDeadlineMaxRetries = 1`。
- **退避形状**：新增 `agentBackoffSleep`，`base × 2^(attempt-1)`，位移硬夹在 `0..3`（`agent_recovery.go:105-132`），即单次最长 `8 × base = 8s`。
- **可重试白名单**：新增 `isAgentInferenceRetryable`（`agent_recovery.go:134`），显式排除 `ErrQuotaExhausted`、`ErrToolBridgeMalformed`、`ErrEmptyResponse`、客户端断连、402/403、跨 cell 路由错误——即「确定性失败不重投」。

首版的隐含前提：只要 Bridge 自己重试够多次，客户端就会看到成功。

---

## 3. 失败模式

首版不够，且失败方式分六类，前四类每一类都是「重试机制自己制造的新故障」，而不是原 502 没修好。

### 3.1 重试痕迹回灌历史，触发下一轮再失败

`34247fc` 把 `[bridge:auto-retry] recovered after N auto-retry step(s) (...)` 拼进正常答案文本，客户端把成功回复连同说明一起存进历史，下一轮原样发回上游，模型开始复述桥接层诊断语。

- 修补：`6904af6`（2026-10-17，strip `[bridge:auto-retry]` in OpenAI responses）与 `9825734`（2026-10-17，成功答案不带重试诊断）。
- 最终形态：`agent_recovery.go:18-20` 只保留前缀常量与一条严格正则，`:58-61` 在入站清洗时剥离；说明只在**最终失败**的错误消息里保留（`:391` 的 `[auto_retries=%d: ...]`）。
- 被否决方案：把说明拼进正文让人可见（`34247fc` 原版）。否决原因是历史可回灌的任何文本都会变成模型输入，观测信息必须走响应头/日志旁路，不能占正文通道。

### 3.2 中间层吞掉幂等信号，重试预算被叠乘

`docs/pitfalls/05-launcher-and-operations.md:17` 第 ④ 条记录：线上 NewAPI `v1.0.0-rc.44` 在 `relay/helper/stream_scanner.go` 把 Bridge 发出的流内 `event: error` 记为 `soft_errors=1` 吞掉并正常断流，同时丢弃 `x-should-retry: false`。

后果：客户端只收到 `message_start` + `ping` 就断流，报 `Streaming response ended before any complete data was received`，然后按自己的策略**回退非流式重发**。Bridge 已经重试过 5 次，客户端又叠一层，两侧都不知道对方在重试。

修补：打 `newapi-claude-error-compat-7925ec3.patch`，让网关原样转发流内 `event: error` 并透传上游状态码与 `x-should-retry`。

### 3.3 重试预算收缩把「可恢复」变成「新错误」

`ab6b3af`（#213 / PR #214，2026-10-18）：首轮失败后原位重试时把 `turn.followUp` 置 `true`，prompt 预算从 **170,000B 收缩到 120,000B**，原本首轮放得下的会话在重试时返回 `400 [bridge:too_large]`；同一轮还因源读取白名单过窄误报 `502 [bridge:source_unavailable]`。

结论：重试必须复用**首次请求的预算档位**，否则「重试」这件事本身会让一个 5xx 变成 4xx（从可重试变成不可重试）。后续收口见 `docs/agent-thread-recovery.md:67`：预算不够时自动 `restart()` 回退到建线程预算重发，而不是报错。

### 3.4 无人值守的后台请求放大成重试风暴

`docs/pitfalls/05-launcher-and-operations.md:30`（#39 / Issue #250）：Codex Desktop 在主对话进行时后台调 `codex_memories_write::phase1`，硬编码 `model: "gpt-5.6-luna"`，Bridge 不认识该模型 → 连续 **5 次 503** 重试并抢占网关并发槽位；若强行转发上游还会创建一次性垃圾线程，白耗号池 6h 配额。

修补（`2fe2549` + `48986a0`，#250 / PR #254，2026-10-19）：入口检测 `isCodexBackgroundMemoryModel` 后 **0ms 直接返回空 `response.completed`**；`claude-notion.py` 首次写入 `request_max_retries = 6` / `stream_max_retries = 8` 并关闭 `memories = false`；同一提交首次把 `429` 与非跨区 `5xx` 统一标 `ShouldRetry = true` 并下发 `Retry-After: 5`。

### 3.5 分类反向错标（可重试 ≠ 频控 / 402 ≠ 5xx）

- `01db67f`（2026-10-23，refs #319）：不能因为「允许重试」就把 `HTTP 400 / UserValidationError` 改报 `rate_limit_exceeded`，见 `docs/agent-thread-recovery.md:13-17`。
- `96a55e1`（#469 / PR #471，2026-10-27）：瞬时 429 原本返回 `402 quota_exhausted`，客户端视为终态不再退避 → 改 `503 overloaded`。
- 同一方向的反向约束（`internal/proxy/upstream_errors.go:32-36`）：号池整体额度真耗尽时刻意**不返回 503**，而返回 `402 billing_error` + `x-should-retry: false`，源码原话是 `It is deliberately not a 5xx/overloaded error, which clients retry with backoff`，避免客户端无意义退避数分钟。

### 3.6 幂等假设破裂：为「客户端会原样重试」而保留脏会话（本簇最硬的一次回滚）

这一条是「退避」与「幂等」互相打架的地方，三次提交在 2 天内来回翻烧饼（跨度按 author date 记录时区归日，`-0800` 归日为 3 天）：

1. `a3e9b15`（2026-10-31，经 PR #507 合入）：`fix(word): preserve continuation binding on transient error`——瞬时错误时保留 Word 增量会话绑定，赌客户端重试能命中同一 `convID`。
2. `e9cc8fe`（**#616 / PR #617**，2026-11-02）：`Fixes #616` 增量轮 `word_invalid_tool_response` 原地自愈（驱逐脏 WebSocket + 同 `convID` 续接），并写入「增量轮 502 保留 `.word_threads.state` 绑定，使客户端重试 100% 命中 `continuation_hit=true`」。改动量 `5 files changed, 204 insertions(+), 8 deletions(-)`。
3. `29e96df`（**#616 / PR #619**，同日 2026-11-02）：`Refs #616` 把第 2 步的绑定保留**撤销**。

撤销理由写在 `docs/word-tool-recovery.md:102`，原文是「2 次原地重答均已向远端 `convID` 提交请求并写入了 2 轮错误回复，远端会话上下文已与客户端历史失步且处于污染态，仅在未提交上游前取消（`!meta.wasSubmitted()`）时保留绑定」。本簇把它提炼成一句（**这句是笔记作者改写，非仓内原文**）：**提交成功不等于回复正确**。

代码只改了一个条件（`internal/proxy/word.go:1224-1225`，HEAD 现状）：

```go
if fallback || meta.wasSubmitted() {
    globalWordThreads.delete(bindKey)
}
```

被撤销的写法是 `if fallback || (meta.wasSubmitted() && !meta.retriedInPlace)`。终版口径：**只要已经提交过，一律视为不可重放**，仅在未提交前被取消（`!meta.wasSubmitted()`）时保留绑定。

同簇的「不放大」约束还有一条：pitfall 条目 **67**（`docs/pitfalls.md:120`，refs #430 / #434 / #437）记录 Word 增量轮 `word_invalid_tool_response` 原地重试上限保持 2 次、「不放大为 4 次」，避免漏包 JSON 触发全量重放风暴。

---

## 4. 终版方案

终版收在 `59ddf13`（**Fixes #663 / PR #664**，2026-11-06）+ `8ec63f1`（Refs #663 / PR #665 证据归档），19 次提交之后第一次承认：单靠代理层重试修不完，必须四层一起动。

| 层 | 改法 | 落点 |
| :--- | :--- | :--- |
| 观测 | `log_format notion_cloud_gateway_errors escape=json` + `map $status $notion_cloud_is_5xx`，**仅 5xx** 落 `/var/log/nginx/notion-cloud-gateway-errors.log`，Promtail `gateway-errors` job 推 Loki | 云端 Nginx / Promtail（仓外） |
| 停机 | `compose.yaml` 给 `newapi` 容器加 `stop_grace_period`（文档记 30s） | 云端 compose（仓外） |
| 网关 | `location = /v1/responses` 与 `/v1/messages` 加 `proxy_next_upstream error timeout http_502 http_503 non_idempotent; proxy_next_upstream_tries 3; proxy_next_upstream_timeout 15s` | 云端 Nginx（仓外） |
| 客户端 | Codex profile 默认 `request_max_retries` **6 → 12**、`stream_max_retries` **8 → 15**，新增环境变量动态覆盖 | `claude-notion.py:2327-2342` |

仓内唯一进代码的是客户端这一层（`59ddf13`，`7 files changed, 47 insertions(+), 16 deletions(-)`）：

- `claude-notion.py:2327-2328` 常量提档；`:2331` / `:2338` 新增 `_codex_request_max_retries()` / `_codex_stream_max_retries()`，只在 `raw.isdigit() and int(raw) > 0` 时覆盖。
- 两个写入点都改走函数：`:2356` 渲染 provider table，`:2465` 补齐已有 `config.toml` 的缺省键（历史遗留文件没有该键时也要补上）。
- 明确的「不改项」：Codex CLI 是闭源 Mach-O/ELF 原生编译，不做二进制篡改，只在启动器写 TOML 的层面增强（`issue-663-gateway-502-diagnosis-20261106.md:64-65`）。
- 明确的「不做项」：不对正常流量开全量详尽日志，保住高吞吐下的日志开销，只采故障流。

终版把退避窗口从约 15 秒拉到 60 秒以上，正好跨过实测的 47.923s。这是这一簇唯一一次「窗口对齐真实恢复时间」而不是拍脑袋加次数。

---

## 5. 防线

**门禁落在哪一层**：5xx 计数落在网关边缘层（Nginx → Loki），重试安全性落在 Bridge 代理层（Go 单测），客户端参数落在启动器层（Python 单测）。三层各有一条独立可跑断言。

### 启动器层（本轮实跑，非引用旧记录）

退避默认值与环境变量覆盖：

- `test_claude_notion.py` `CodexBridgeTest` 断言云端与本地两套 profile 均含 `request_max_retries = 12` / `stream_max_retries = 15`，并对 live `config.toml` 回读断言。
- 新增 `test_codex_retries_config_and_env_override`（`59ddf13` 引入）：默认渲染出 12/15，注入 `CODEX_REQUEST_MAX_RETRIES=20` / `CODEX_STREAM_MAX_RETRIES=25` 后渲染出 20/25。

```text
$ python3 -m unittest test_claude_notion.py
Ran 138 tests in 8.366s  ->  OK   (exit 0)
```

### 代理层（本轮实跑）

幂等与「绝不重复提交」：

- `internal/proxy/agent_recovery_test.go` 共 **35** 个 `Test` 函数，关键四条：
  `TestAgentRecoveryTransientCursorPageErrorIsPendingAndNeverResubmits`（`:831`）、
  `TestAgentRecoveryUnreadableNewestPageNeverFailsTurnOrResubmits`（`:1066`）、
  `TestAgentRecoveryFollowUpDeadlineThenRestartNoDuplicateSend`（`:602`）、
  `TestAgentRetryNoticeStrippedOnClientEchoAndAppendedOnExhaustedError`（`:1605`）。
- `internal/proxy/word_continuation_test.go:1885` `TestIssue616IncrementalInPlaceRecoveryEvictsDirtyWSAndStripsSuggestions`：`29e96df` 把断言从 4 个 signal 改回 **3 个**（turn1 + turn2_attempt1 + turn2_attempt2），`signalConns` 断言 `1 / 1 / 2`（attempt=1 复用旧连接、attempt=2 驱逐后拨新连接），三次都保持 `isNew=false` 且 `convID` 不变，并断言 attempt=2 只发增量 delta + `Format correction`、**不再重放首轮全量历史**。

```text
$ go test ./internal/proxy -run 'TestAgentRetryNoticeStrippedOnClientEchoAndAppendedOnExhaustedError|TestIssue616IncrementalInPlaceRecoveryEvictsDirtyWSAndStripsSuggestions|TestAgentRecoveryTransientCursorPageErrorIsPendingAndNeverResubmits' -count=1
ok  notion-manager/internal/proxy  1.003s   (exit 0)
```

### 契约层

`x-should-retry` 在测试里共 **26** 处断言，分布在 6 个文件（`upstream_error_class_test.go:108-109` 与 `:314-315`、`agent_summary_validation_test.go:117`、`openai_test.go` 8 处、`agent_recovery_test.go` 7 处、`agent_size_test.go` 5 处）。生产侧写入点只有两处：`agent_recovery.go:517` 设 `x-should-retry`，`:519` 在 `ShouldRetry` 为真时补 `retry-after: 5`。

### 线上埋点门禁

`8ec63f1` 记录的确证流程：先加临时 `location = /test-probe-502` 打探针，回读 JSON 确认 `status/upstream_addr/request_time` 字段齐全并已入 Loki；验完就地删 location + 平滑重载 Nginx；再用生产真实 502 记录二次回读确认；最后 `./scripts/deploy-remote-safe.sh --blue-green`，Green 在 `:18085` 过 `/health` 与 `/v1/models` 后无感切割。

---

## 6. 失效边界与可迁移性

### 已知的四处失效边界

1. **`proxy_next_upstream_tries 3` 在单 upstream 下大概率为空操作**（推断，未线上实测）。该指令语义是「换下一台 upstream server，最多换 3 次」，而 Nginx 当时只有 `127.0.0.1:13001` 一台；没有第二台可选时，这条容灾不构成任何重试。要么补第二 upstream（蓝绿 :18083/:18085 其实已具备条件），要么改走显式重试，否则该修复只存在于文档里。

2. **`non_idempotent` 是双刃，直接决定放大倍数**。默认 Nginx 不把 POST 重投下一台；打开它之后，一次用户轮次的理论上游提交上界为 `客户端 12 × nginx 3 × bridge agentSubmitMaxAttempts 5 = 180`（乘法上界，未实测）。这个乘积只有在下游具备幂等键（bridge 的 thread 绑定 + `clientMessageID`、Word 的 `convID`）时才安全，否则 502 的自愈手段会变成重复扣额度的自我 DDoS。

3. **退避窗口拉长是「对齐本次故障」而非「对齐恢复时间上界」**。60s 覆盖的是实测 47.923s，冷镜像拉取或 DB 迁移慢到 >60s 时同样穿透；且 retries=12 会把用户可感知的失败时间推到分钟级，故障期排队会放大整体延迟。

4. **`stop_grace_period` 在仓内是「锚点条件注入」，缺锚点即静默跳过**。`scripts/deploy-remote-safe.sh:564-568` 只有当 compose 文本存在 `restart: unless-stopped` 或 `restart: always` 时才追加 `stop_grace_period: 120s`，两个锚点都没有时无任何告警、脚本 exit 0。同时口径已分叉：文档写 30s（`docs/pitfalls/05-launcher-and-operations.md:68`），脚本注入 120s；且该注入早在 2026-10-19 的 `ad58dd7`（#272）/ `947e25e`（#270）就存在，脚本最后一次改动是 2026-11-01 的 `e9dda62`，即 **PR #664 根本没动这个脚本**——「compose 缺 stop_grace_period」描述的是云端实机状态，不是仓内工具状态，属未收口的口径差。

补充边界：埋点只覆盖 Nginx 边缘 5xx。首包 HTTP 200 已下发后再断流的情况（`docs/pitfalls/05-launcher-and-operations.md:74` 记录 Nginx 只能在 Stream ID 上发 `RST_STREAM (INTERNAL_ERROR, code 0x2)`）**不会进 5xx 日志**，只能靠 `X-Bridge-Trace` / `scripts/trace-session.py` 定性，5xx 面板对这类故障是盲区。

### 可迁移性标注

| 结论 | 换个系统是否成立 | 成立到什么程度 |
| :--- | :--- | :--- |
| 重试前先分类，确定性失败（配额、路由、参数）显式返回不可重试标记，且中间代理不得吞掉该头 | 成立 | 高。任何多层重试链路（RPC 网格、消息消费、CDN 回源）都适用，是本簇唯一硬收益 |
| 客户端退避窗口必须 ≥ 上游实测恢复时间，而不是「多试几次」 | 成立 | 高。前提是先有结构化 5xx 埋点把恢复时长量出来，否则数字是猜的 |
| 一旦请求已提交成功，就不得假定可原样重放（本簇用 `wasSubmitted()` 一刀切） | 成立 | 高。等价于「写操作不进重试」，适用于所有有状态的会话/事务型接口 |
| 观测信息走响应头与日志旁路，绝不进可被回灌的历史正文 | 成立 | 高。等价于「任何写进模型上下文的文本都是下一轮的输入」 |
| 无人值守的后台自动请求必须在入口短路，否则它带着重试预算变成风暴源 | 成立 | 高。等价于「后台任务不享有交互式退避预算」 |
| 指数退避位移夹在 `0..3`、attempts=5 的具体预算组合 | 部分成立 | 中。形状可抄，数值须按自己链路重算；本仓 `8 × base = 8s` 是按上游轮询抖动定的 |
| 改启动器注入 TOML 绕过闭源客户端写死的重试次数 | 不成立 | 低。Codex 二进制专属，其他闭源客户端未必有配置面 |
| `bindKey` / `convID` / 全局连接池驱逐的具体粒度 | 不成立 | 低。Word WebSocket 池专属，迁移时只需保留「提交即视为污染」这条判据 |

反例警示（面试追问层最值钱的一句）：拉长客户端退避在缺幂等键与限流分流的前提下，会把单点故障放大成排队风暴。本仓敢把 12/15 提上去，前提是同一批提交已落好 `x-should-retry: false` 把确定性失败挡在重试之外、号池侧有软冷却（过载/429 冷却 30s、配额耗尽冷却 5m）分流。这两条防线任一缺失，就不该拉长退避。

---

## 时间线表

| 日期 | 短 SHA | PR / Issue | 这次修了什么 | 为什么还漏 |
| :--- | :--- | :--- | :--- | :--- |
| 2026-10-12 | `1f77b31` | #11 / PR #12 | 首轮失败改为线程内原位重试，不新建会话 | 只管会话保持，未定义「什么错误可重放」 |
| 2026-10-14 | `b21c428` | #96 / PR #97 | 重建时换 HTTP/2 transport、恢复过期 `correction_pending`、重试瞬时上传 | 只覆盖上传与连接层，502/504 类推理失败未纳入 |
| 2026-10-15 | `0eac81a` | #123 / PR #124 | Bridge 侧统一 auto-retry + self-heal 502/504/5xx/超时，定下退避形状与可重试白名单 | 退避全在代理内部，客户端仍按默认次数快速放弃 |
| 2026-10-15 | `34247fc` | #123 / PR #126 | 终端展示重试轨迹 `[bridge:auto-retry]` | 说明文本进正文，会被历史回灌、被模型复述 |
| 2026-10-17 | `6904af6` | 经 PR #182 路径合入 | 从 OpenAI 响应剥离重试说明，中间轮 developer 项不入 system | 重试分类仍粗，429/5xx 与确定性拒绝混标 |
| 2026-10-18 | `ab6b3af` | #213 / PR #214 | 修源读取误报 `502 [bridge:source_unavailable]` 与首轮失败重试报错 | 原位重试把预算收缩到 120,000B，把 5xx 变成 400 |
| 2026-10-19 | `2fe2549` `48986a0` | #250 / PR #254 | 补 `Retry-After` 与 `x-should-retry`、可重试统一 SSE `response.failed`、入口短路 luna、写入 6/8 退避 | 6/8 只覆盖 Codex，云端容器重启 40s 空窗照样穿透 |
| 2026-10-19 | `fbe706e` | #287 / PR #294 | 重试 404 确认的 `createAgentThread` 断连，submit 单次超时 12s→25s | 预算加了，「绝不重复提交」的断言约束还没成型 |
| 2026-10-23 | `01db67f` | refs #319 | 区分可重试拒绝与频控，400 不再改报 `rate_limit_exceeded` | 反方向（终态额度被当 5xx 重试）未处理 |
| 2026-10-27 | `96a55e1` | #469 / PR #471 | 瞬时 429 返回 `503 overloaded` 而非 `402 quota_exhausted` | 分类修完，Word 侧「保留绑定赌重放」的新隐患埋下 |
| 2026-10-31 | `a3e9b15` | 经 PR #507 合入 | 瞬时错误时保留 Word continuation 绑定 | 前提是客户端会原样重试且远端未被写脏，两个前提都不牢 |
| 2026-11-02 | `e9cc8fe` | #616 / PR #617 | 增量轮原地自愈（驱逐脏 WS + 同 `convID` 续接），并 502 保留 bindKey | 2 次原地重答已把 2 轮错误写进远端会话，保留即固化污染 |
| 2026-11-02 | `29e96df` | #616 / PR #619 | 撤销 bindKey 保留，恢复「已提交即删」（`word.go:1224`），测试 4 signal 缩为 3 | 幂等口径收住了，网关侧 502 根因与埋点盲区未动 |
| 2026-11-06 | `59ddf13` | #663 / PR #664 | 502 结构化埋点方案 + Codex 退避 6/8→12/15 + 环境变量覆盖，窗口拉到 >60s；踩坑第 12 条与 `pitfalls.md` #86 也是本提交写入 | nginx/compose 改动都在仓外，仓内无门禁覆盖服务端配置漂移 |
| 2026-11-06 | `8ec63f1` | #663 / PR #665 | 归档 126 行排查与确证证据件，另在 `docs/INDEX.md` 加 1 行索引 | 纯文档层，`proxy_next_upstream` 是否真生效仍无实测 |

---

## 本簇量化统计

全部由本轮在 `/Users/mac/Code/notion-code-bridge` 实跑命令得到。

- **相关提交数：19**。集合定义为「主链上的非 merge 提交，且 subject 或 diff 直接对退避 / 重试分类 / 幂等绑定 / 埋点动手」，即 `b21c428 cbf42de 0eac81a 34247fc 6904af6 9825734 34eec44 ab6b3af 2de1810 4d2ebee fbe706e 01db67f dea3177 96a55e1 a3e9b15 e9cc8fe 29e96df 59ddf13 8ec63f1`，每条均经 `git merge-base --is-ancestor <sha> HEAD` 确认可达（exit 0）。

- **集合口径与去重**（实跑 `git show <sha> | git patch-id --stable`）：集合内 19 条 patch-id **互不相同**，不存在可去重对，因此 **19 个提交 = 19 个不同 patch**。但 Issue #250 那组改动是**经两个 PR 双落 main**：`2fe2549` + `48986a0` = **PR #254**，`2de1810` + `4d2ebee` = **PR #260**（`gh api commits/<sha>/pulls` 交叉核对口径）。重复对应读作 (`2fe2549` ↔ `2de1810`) 与 (`48986a0` ↔ `4d2ebee`)，后一对 patch-id 完全相同（均 `1e611a17…`），前一对同 subject 同 diffstat 但 patch-id 不同（`2e941b4c…` 对 `e6e45bc2…`）。集合只收了 PR #260 那一半，所以「19 个提交」不能再下推成「19 次独立返工」——同一批改动在 main 上占了两行。

- **正文另引三个集合外提交**（解释 19 与 22 的差额）：`1f77b31`（#11 / PR #12，前史，列入时间线但不入量化集合）、`2fe2549` 与 `48986a0`（PR #254 那一半，与集合内 PR #260 那一对内容重叠，§3.4 叙述里引的是它）。三者全纳入为 **22 提交 / 60 文件**（`git show --name-only` 去重实跑）；只把集合内的 `2de1810 4d2ebee` 换成 `2fe2549 48986a0` 时文件并集仍是 **58**，说明两种取法对文件数不敏感。

- **涉及文件数：58**。命令 `git show --name-only --pretty=format: <上述 19 SHA> | sed '/^$/d' | sort | uniq -c`。

- 改动最频繁 Top 3：`internal/proxy/agent_recovery.go` 8 次、`internal/proxy/agent_thread.go` 7 次、`internal/proxy/openai.go` 与 `openai_test.go` 各 5 次。

- 三个核心文件区间增量：`git diff --shortstat b21c428~1 8ec63f1 -- agent_recovery.go word.go claude-notion.py` → `3 files changed, 5673 insertions(+), 106 deletions(-)`。

- **首修到终修跨度：23 天**（`b21c428` 2026-10-14 → `8ec63f1` 2026-11-06）。若从 Issue #123 首版修复 `0eac81a`（2026-10-15）起算到 `59ddf13`（2026-11-06），按提交自身偏移归日为 **22 天**——这条**会随归日方式翻转**：`0eac81a` 作者是 `-0400`，按 UTC 或 `+0800` 归日落到 10-16，跨度变 **21 天**。

- **日期归日口径（该仓时区混用，必须交代）**：本文日期一律取 **author date 并按提交自身时区归日**（`git log --date=short`）。实测时区不一：`b21c428` 为 `-0400`、`e9cc8fe` / `a3e9b15` 为 `+0800`、`59ddf13` 为 `-0800`。敏感性复核：按 UTC 归日仍是 `10-14 → 11-06`（23 天）；按 `+0800` 归日两端各进一天成 `10-15 → 11-07`，**跨度不变仍 23 天**。

- **一次回滚，实际间隔 8 分 13 秒**：`e9cc8fe` 引入 bindKey 保留 → `29e96df` 撤销，两者 author date 同为 `+0800 2026-11-02`（Unix 1793609441 与 1793609934，差 **493 秒**），5 种常见归日方式下都落同一天，结论不翻。若从更早的 `a3e9b15`（2026-10-31 `+0800`）算起，整个「保留绑定」尝试弧按 author date 或 UTC 为 **2 天**，按 `-0800` 归日 `a3e9b15` 落到 10-30 则变 **3 天**。

- **退避档位三次变化**：客户端 5 次（闭源二进制写死）→ 6/8（`2fe2549` / PR #254，集合外 twin，集合内对应改动是 `2de1810` / PR #260，2026-10-19）→ 12/15（`59ddf13`，2026-11-06）。

- **本轮实测验证**：`python3 -m unittest test_claude_notion.py` → 138 tests / 8.366s / OK / exit 0；`go test ./internal/proxy -run '三条关键用例' -count=1` → ok 1.003s / exit 0。

- **未实测项**：`proxy_next_upstream_tries 3` 在单 upstream 下的实际行为、`x-should-retry` 经网关透传后的线上取值、compose 缺锚点时的注入跳过——三条均无仓内可跑用例，正文已标为推断。补一条可复核事实：**仓内没有任何 nginx 配置文件**（`*.conf` 零命中，`proxy_next_upstream` 只命中 3 个 Markdown），因此 upstream 条目数在仓内根本数不出来，只能采信 `docs/pitfalls/05-launcher-and-operations.md:67` 与 `docs/pitfalls.md:142` 的自述。

- **行号与字节口径**：全文代码行号一律以素材仓 HEAD `678e919` 为准，未混用提交态行号；文档给的字节数（`170,000B` / `120,000B` 等）仅原文引用，不参与本簇二次运算，也未自行按转义解码重算。
