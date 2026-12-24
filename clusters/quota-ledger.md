# `quota-ledger` 额度耗尽与瞬时限流 · 扣减账本与并发同步

素材仓：`/Users/mac/Code/notion-code-bridge`（只读）

锚点：Issue #552 #572 #537 #558 #204 #418 #469 #476 #646 · PR #14 #36 #38 #101 #134 #135 #205 #225 #297 #301 #429 #432 #470 #471 #478 #479 #480 #483 #505 #545 #556 #558 #563 #564 #566 #579 #648 #682

口径说明：下文每个数字后标注取得方式，`git` = 实跑 `git log/show`，`read` = 直读文件确认行号，`gh` = 只读 `gh issue view` / `gh api`，`test` = 当轮实跑测试，`未实测` = 未验证。

两条通用口径：行号一律以素材仓 HEAD `678e919`（工作树干净）为准，引提交态行号才另标 `@<sha>`；日期按 author date 归日，该仓混用 `+0800` / `−0700` / `−0800` 三种时区，按 UTC 归一时簇尾会多一天（第 7 节已双标）。

---

## 先说人话

账号额度这件事。35 天、46 个提交，两个主题：一是把「临时被限流」和「额度真用完了」分开判断，别把正常账号锁死；二是面板怎么从「总数相减」改成「逐笔记账」，以及异步查询带出来的并发丢数。

## 1. 现象与背景

Bridge 夹在下游客户端（Claude Code / Codex / OpenCode / NewAPI 网关）与多家订阅上游（Notion、Codex、Perplexity、Kiro、Zed）之间，它要把「这个号还能不能用」同时翻译成三件互不等价的东西：

- 路由决策：这个号还选不选
- 出站语义：客户端该不该重试
- 账本：这笔请求扣了多少额度、还剩多少

四类事故反复出现，都是同一个根因的不同侧面：**把不同性质的信号压成了同一个布尔量**。

- **瞬时限流被当耗尽**（`gh` Issue #418 + `read` 日志）：一个 Perplexity Max 号在 13 分钟里连发约 100 个分块请求（`chunks=8`），第 3 轮跑到 36 秒撞上游 HTTP 429。`RefreshAccountQuota` 已查实 `basic remaining ~492`、`eligible=true`，代码仍走 `else` 分支调 `MarkInferenceUnavailable`，把号锁死约 26 分钟（`gh` Issue #418 时间线 `05:11:55 → 05:14:43`）。同一事件在 `docs/pitfalls/04-word-and-perplexity.md:23` 记为剩余 `555/600` 且封禁 26 分钟。
- **耗尽被凭证刷新洗掉**（`gh` Issue #552）：5 个 Codex 号中 3 个 Plus 的 7d 周窗口 `allowed=false, limit_reached=true` 已 100% 用满，重置点 `2026-11-04 14:35~15:04 CST`。`syncTokenChangesFromDir` 一见到磁盘新 token 就清 `QuotaExhaustedAt`，随后 `checkCodexQuota` 又 4/5 超时，网关把并发继续派进耗尽渠道（`CH #7 并发 2`，首请求 `latency_ms=510034` / `285623` / `261280`，最终才被动吃 `429 usage_limit_reached`）。
- **账本无法归因**（`gh` Issue #537）：Kiro 学生号月度 1000 credits，面板只能显示 `allocated 1000 → used 112.14 → remaining 887.86`。2026-10-30 那批 115 次调用里，一笔客户端请求实际含多次底层步（tool_use 推进），既分不清「请求数 vs 步数」，也答不出「这一笔扣了几积分」。
- **并发写盘丢更新**（`read` + `git`）：额度状态被三条路径并发改写（选号同步刷新、`RefreshAccountQuotaAsync`、`recheckExpiredCodexQuotaWindows`），落盘是整文件覆盖，后写者赢。

影响半径（`gh` Issue #552/#418）：号池 13~14 个账号、5 个 provider、三条协议入口（`/v1/messages`、`/v1/chat/completions`、`/v1/responses`）。误锁一个 Max 号等于让出该档位全部吞吐，并把可重试的限流转成不可重试的 402 直接打到用户界面。

---

## 2. 首版方案

- `d644f98`（2026-10-12，PR #14，Issue #6，`git` 日期 + `gh` 关联 PR）：不再自己数 token，直读 Notion 原生 `getCreditRateLimitStatus`，把 `window` / `billingPeriodWindow` / `allowances[]` / `modelSelectionDecisions{}` 落成快照（`read` 解析入口 `internal/proxy/credit_status.go:312`，请求 `:435`），派生 8 个显示态（`read` `CreditState*` 常量 8 个，`:46` 起）。

- 同日 `eb2301c`（PR #14，按 author date 记录时区 −0700 与 UTC 均与上笔同日）补「完整窗口证据」：`Limit` / `Used` 一律 `*float64`，null 不许读成 0（`read` `credit_status.go:467 floatPtrVal`、`:682 windowUsable`），并按周期分池聚合、路由 rank 分层（`read` `account.go:2661 rankNative = 1`）。

- 出站语义在 `35b4a63`（2026-10-13，PR #36）定型：耗尽回 `402 billing_error` 且 `x-should-retry: false`，故意不做 5xx，避免客户端退避重试放大（`read` `internal/proxy/upstream_errors.go:36`、`:53`）。

- 号内两把锁由 `68e1964`（PR #9）与 `c3f217f`（2026-10-16，PR #134 / Issue #132）落成：`QuotaExhaustedAt`（临时）与 `PermanentlyExhausted`（免费号永不复权），恢复只认 API 查证（`read` `account.go:994`、`:1155`）。

当时思路一句话：**上游是唯一权威，本地只存快照，能查就查，查不到就不用这个号**。

---

## 3. 失败模式

首版把「查得到」当成「查得对」，四条破口先后暴露。

### 3.1 证据缺失被误判为证据矛盾

Notion 在滚动窗口零消耗时不下发 `resetsInSeconds`（倒计时只在产生消耗后启动）。首版 `confirmsUse` 无条件要求重置时间有效（`git` 取 `d644f98` 版本源码可见 `cs.Rolling == nil` 即拒、且必须 `rollingResetAt()` 成功），于是满血号被判 `CreditStateIncomplete`、`creditRemaining` 返回 `false`，进不了 `rankNative`，面板显示「窗口数据不完整或自相矛盾」。

- 修于 `c4194e0`（2026-10-18，PR #205，Issue #204）：新增 `rollingResetSeconds`（`read` `credit_status.go:485`）与 `rollingIdleWithoutReset`（`:504`），只放过「`used == 0` 且顶层 / `Rolling` / rolling allowances 三处均无倒计时」，`used > 0` 缺倒计时或倒计时为负仍拒。
- 被否决方案 A：缺失即按窗口长度 6h 反推重置点（`gh` Issue #204 修复方案段列为反面）。理由是猜错方向会把上一周期未重置的号当满血号发流量，比误拒更贵。
- 被否决方案 B：数字照显、状态照绿。理由是「数据不全」与「可用」混显会让运维按错数据加号。
- 更早的 `2b76b21`（2026-10-16，PR #135 / Issue #132）已为 `rate_limited` 响应从 `allowances[]` 兜底取 rolling reset（`git show --stat` 仅 +19 行），说明同一字段缺失当时只补了一半路径。

### 3.2 三类失败共用一个错误值

`ErrQuotaExhausted` 定义在 `read` `internal/proxy/notion.go:28`，但 Perplexity 把 HTTP 429 与流内 `error_code: rate_limit` 也 wrap 成它（`read` `perplexity.go:3022`、`:3728`）。选号层因此分不清「等 20 秒」和「等 7 天」。

修复分四刀，且每刀只解决一半：

- `3ab2b09`（2026-10-26，PR #429）引入与耗尽语义分离的 `cooldownUntil`（`git log -S cooldownUntil` 显示该字段由此提交引入；`read` `account.go:286 SetCooldown`、`:302 IsCoolingDown`）。
- `ba60c88`（2026-10-26，PR #432，Issue #418）把突发自身压回去：分块间 `250ms` 节流（`read` `perplexity.go:35`、`:2899`），瞬时 429 原地退避 `1500ms × (n+1)` 最多 2 次，且显式排除 `remaining_pro":0` / `quota_exhausted` 响应体（`:36`、`:2989-3010`）。
- `96a55e1`（2026-10-27，PR #471，Issue #469）把瞬时 429 的出站码从 `402 quota_exhausted` 改为可重试的 `503 overloaded_error`。
- `e3eef49`（2026-10-27，PR #470，Issue #469）修选号侧：池内唯一 Max 号正在 20s 冷却时，不再因共存 Pro 号而误报永久性的 `400 model_unavailable`，冷却号在选号循环里被跳过而非判为套餐不支持（`read` `perplexity.go:1441`）。
- 被否决方案：429 一律盲重试不查额。理由是 `remaining_pro: 0` 的真耗尽重试只会加深上游风控，402 语义下重试本就无意义（`read` `upstream_errors.go:32-38` 注释明确写了「不是临时服务端故障，直接重试不会恢复」）。
- 被否决方案：冷却直接设 30 分钟。理由是与原锁死等价，只是换个写法。

### 3.3 账本先建错了单位

`094ce31`（2026-11-01，PR #556，Issue #537）先出请求级明细，但直接吃 `magpie usage --csv all` 的列名，与上游真实列（`time` / `served_model` / `cache_read_tokens` / `agent` / `request_id`）不齐，落库的 `request_id` 全是本地 SHA-1 合成值。

- `c9229d1`（2026-11-01，PR #558）重写 `parse_magpie_usage_csv` 字段映射，优先取原生 `request_id`，并改用 `magpie quota kiro --json` 单一入口（`git show --stat` 该提交 `+94/−49`，只动 `scripts/sync-kiro-quota.py` 一个文件）。
- `ee8240b`（2026-11-01，PR #563）解决跨月：月度重置后历史调用被 clamp 到 `allocated`，改为按 `windowStart = resetAt − 1 month` 切边界（`read` `kiro_quota.go:404 KiroBillingWindowStartUnix`、`:504 priorBoundary`）。
- `b8cdf32`（2026-11-01，PR #566）才定成扣减制：每条 `-X.XXXX` 四位小数（`read` `RoundKiroCredits` `kiro_quota.go:224`）、`remaining_credits_before → after` 逆推、全周期校准仅在 `rawWindowSum ∈ [0.5, 1.5] × measuredUsed` 带内才按 `scale` 缩放并把残差补给首条（`read` `kiro_quota.go:516-546`）。
- 被否决方案：只展示上游「剩余总积分」不做逐笔扣减。理由是答不了「这一笔扣了多少」，也审计不出号池是否被单号吃空（`gh` Issue #537 观测盲区段）。
- 被否决方案：纯 token 估算硬映射积分。理由是费率漂移（`read` `kiro_quota.go:205` Kiro Opus 2.0x / Sonnet 1.3x / Haiku 0.4x，基准 `:19` 5.0 credits/1M 有效输入、缓存 0.5x、输出 5.0x（口径注释在 `:15-18`）），估算只配当无实测兜底。

### 3.4 性能优化引入丢数

`1471396`（2026-10-18，PR #225，Issue #223）把热路径上同步 3-POST 预检（约 630ms，`gh`/`read` `docs/pitfalls.md` 条目 #30 记有实测口径）改成 stale-while-revalidate + `liveQuotaInflight` 去重（去重雏形见 `d4cfb4b`，2026-10-14，PR #101）。异步化之后出现新竞态：窗口复查先判 `accountQuotaWindowExpired` 再刷新再立刻 `saveAccountFile`，刷新还没落地，旧态被写回磁盘。

- `6fb9547`（2026-10-31，PR #505，Refs #381）加 `liveQuotaPersist map[*Account]string` 把落盘推迟到刷新完成。但缓存快路径只做 `delete(p.liveQuotaPersist, acc)` 而不落盘，pending 目录被丢。
- 同日 `e49b9bc`（2026-10-31，PR #545，三笔均在 10-31，两种归日口径不翻）收口成 `finishLiveQuotaRefresh(acc, refreshed)`（`read` `account.go:1361`）：只有真刷新成功才消费 pending 目录，快路径也补一次 `saveAccountFile`。
- `ee6c249`（2026-10-31，PR #560，Issue #552/#555）补最后两处：`syncTokenChangesFromDir` 拿到新 token 不再清 `QuotaExhaustedAt`，除非查证确认（Codex 保持、非 Codex 且非 `auth_expired` 才清，`read` 函数起点 `account.go:1690`）；并把 `wham/usage` 并发限成 2 加 502/503/504 两次重试（`read` `codex.go:30-32`、`:693`），对应实测「10 并发下 5 号 4 超时」。
- `201b794`（2026-10-13，PR #38）更早修了持久化撕裂：写盘前在 `acc.mu` 下取快照。
- 被否决方案：账号状态迁 SQLite/Redis 单点。理由是 Bridge 是单机 Go 进程、账号量 < 20（`read` 号池规模见 Issue #418 日志 `4/13 available`），换来的是部署依赖与冷启动迁移成本。
- 被否决方案：给 `syncTokenChangesFromDir` 加全局互斥串行化。理由是会阻塞周期 `RefreshAll`，把丢数换成吞吐塌陷。

---

## 4. 终版方案

收在 `adb8e3d`（2026-11-01，PR #579，Fixes #572），并由 `7473156` + `281ca59`（2026-11-05，PR #648，Issue #646）补最后两个口径（PR 关联均 `gh api /commits/<sha>/pulls`）。

- 三态彻底分离：瞬时冷却 `cooldownUntil`（20s，不参与「耗尽」语义）、窗口耗尽 `QuotaExhaustedAt`（受 `reset_at` 约束）、永久耗尽 `PermanentlyExhausted`（只给无周期号，`info.Codex != nil` 不再误判为死号，`read`/`git show` `account.go:1201` 起 `applyQuotaInfo` 的 `isFree` 判定）。
- 出站三分类：真耗尽 `402 billing_error` + `x-should-retry: false`，瞬时限流 `503 overloaded_error`，套餐不匹配 `400 model_unavailable`，且「号在冷却」不算套餐不匹配。
- 账本原语 provider 无关化：`Canonical*Model` / `*ModelCreditRate` / `Estimate*Credits` / `GroupKiroCallStepsIntoRequestsWithWindow` / `NormalizeKiroRequestAuditEntry`（`read` `kiro_quota.go:110-253`、`:428`）先为 Kiro 建，Zed 复用同一套结构与审计表，只加 `zed/` 前缀解析与 USD 费率（Sonnet 1.0x / Haiku 0.3x / Opus 1.7x，`read` `kiro_quota.go:137`）。
- 无权威余额接口的号池改为纯扣减制：Zed `/client/users/me` 只返回 `plan` 与 `ended_at`，`usage.model_requests.used` 恒 `0`，耗尽时才 `402`，于是按 $10.00/月总额逐笔按费率扣（`gh` Issue #572 实测响应 + `read` `scripts/sync-kiro-quota.py:922` 的 `allocated = 10.0 / 5.0`）。
- 号池运维口径入仓：周期性耗尽严禁手动 `status=2` 下架，靠 `SyncCodexChannelQuotaCooldown`（启动 + 每 2 分钟巡检）与 `ClearChannelQuotaCooldown` 到点自动复权（`read` `AGENTS.md:55`、`docs/pitfalls/05-launcher-and-operations.md:63`）。
- 代价：`internal/proxy/account.go` 里 `acc.IsKiro()` 与 `acc.IsZed()` 各 7 行（合计 14 次出现）；`internal/proxy/*.go` 内两个符号非测试命中 24 行、含测试 29 行（`test` 于 HEAD 跑 `grep -n` 行计数，口径已写明：先前写的「各 13」是 `grep -c 'IsKiro\|ProviderKiro'` 的行数，把常量引用一并算进去了）。账本结构复用但准入分支仍靠 `||` 手工加。

---

## 5. 防线

7 个测试文件共 88 个 `Test` 函数落在这一簇（`test` `grep -c '^func Test'` 逐文件相加，全仓 `internal/proxy/*_test.go` 共 123 个文件）：

| 文件 | Test 数 | 关键断言 |
| :--- | ---: | :--- |
| `internal/proxy/credit_status_test.go` | 28 | `TestIdleZeroUsedRollingWindowConfirmsUse`（#204 回归）、`TestIncompleteWithinLimitWindowCannotConfirmUse`、`TestEffectiveEligibleLegacyBasicZeroDoesNotOverrideWindow` |
| `internal/proxy/account_pool_quota_test.go` | 17 | `TestRefreshAccountQuotaSkipsDuplicateWhenAsyncInflight`、`TestRefreshAccountQuotaStaleEligibleRefreshesAsyncWithoutBlocking`（#223） |
| `internal/proxy/codex_test.go` | 12 | `TestCodexSyncTokenChangesFromDirKeepsExhaustedUntilLiveCheck`（#552）、`TestCodexWhamUsageRequestRetriesTransientFailure`、`TestCodexWindowRecheckPersistsOnlyDueAccount`（#545 补 in-flight 覆盖断言） |
| `internal/proxy/kiro_quota_test.go` | 10 | `TestGroupKiroCallStepsIntoRequestsAndProjectCredits`：`alloc=1000`、`measuredUsed=0.50`、原始步和 `0.41` 带内缩放后合计 `0.5000`，最旧条 `before=1000.0`、最新条 `after=999.5` |
| `internal/proxy/upstream_error_class_test.go` | 11 | 402 与 5xx 的重试语义分类（PR #36） |
| `internal/proxy/usage_joint_providers_test.go` | 6 | `TestJointPerplexityFailoverRecordsTwoAttemptsOneRequest`（切号 2 次 attempt 只记 1 request）、`TestJointProviderTotalEqualsAccountsAndModels`（各维度合计必须相等） |
| `internal/proxy/kiro_routing_test.go` | 4 | `TestZedAuditSnapshotSeparatedFromKiro`、`TestKiroProviderNotCountedInNotionQuotaExhaustion` |

账本同步另有 Python 侧 5 个用例（`read` `scripts/test_sync_kiro_quota.py`），含 `test_sync_zed_deduction_ledger`、`test_sync_multi_account_isolation_exhausted_attribution_and_reset_window`。

落盘防线（`read`）：`usage_stats.go:525` 起 `Save` 走 `withStateFileLock` + 磁盘字节比对，把 `unsaved` 增量重新叠加到磁盘态之上（`mergeJoint` / `mergeBucketMap`），账号删除用 `DeletedAccounts` 单调时间戳（`usage_joint.go:110`），先删后写不会倒序覆盖。

当轮实跑（`test`）：

- `go test ./internal/proxy/ -run 'TestIdleZeroUsedRollingWindowConfirmsUse|TestIncompleteWithinLimitWindowCannotConfirmUse|TestCodexSyncTokenChangesFromDirKeepsExhaustedUntilLiveCheck|TestCodexWhamUsageRequestRetriesTransientFailure|TestRefreshAccountQuotaSkipsDuplicateWhenAsyncInflight|TestGroupKiroCallStepsIntoRequestsAndProjectCredits|TestJointPerplexityFailoverRecordsTwoAttemptsOneRequest|TestZedAuditSnapshotSeparatedFromKiro' -count=1 -v` → 8 `--- PASS` / 0 FAIL，`ok notion-manager/internal/proxy 0.637s`，EXIT=0
- `python3 -m unittest scripts.test_sync_kiro_quota -v` → `Ran 5 tests in 0.040s` / `OK`，EXIT=0
- `make test` = `go test ./...`（`read` `Makefile:35`），`make vet` = `go vet ./...`（`:39`）

埋点与门禁：`[quota-live]`、`[quota]`、`[rate-limit]`、`[refresh]` 四类日志前缀（`read` `account.go` / `anthropic.go`），事故条目入 `docs/pitfalls/README.md` 路由表（`read` #72 / #74 按 HTTP 429/402/401/400 索引）与 `docs/pitfalls/05-launcher-and-operations.md` 第 11 条（#552/#553/#555，`git show ee6c249` 随码提交）。

---

## 6. 时间线

| 日期 | 短SHA | PR/Issue | 这次修了什么 | 为什么还漏 |
| :--- | :--- | :--- | :--- | :--- |
| 2026-10-12 | `d644f98` | PR #14 / Issue #6 | 读 Notion 原生窗口，建 8 个显示态 | 把「缺字段」当「矛盾」，满血号被降权 |
| 2026-10-12 | `eb2301c` | PR #14 | 完整窗口证据 + 分层 rank | 未处理 `rate_limited` 时 reset 来源 |
| 2026-10-12 | `68e1964` | PR #9 | primary/education 角色 + 确认式切号 | 临时与永久耗尽仍未分表 |
| 2026-10-13 | `35b4a63` | PR #36 | 耗尽 → 402 不可重试 | 429/402/401 仍共用 `ErrQuotaExhausted` |
| 2026-10-13 | `201b794` | PR #38 | 写盘前在 `acc.mu` 下快照 | 只防撕裂读，不防后写覆盖 |
| 2026-10-14 | `d4cfb4b` | PR #101 | 实时查额去重 | 去重后异步落盘时序未定 |
| 2026-10-16 | `c3f217f` | PR #134 / Issue #132 | 零重启额度切换 + 热切号 | rolling reset 仍只取顶层字段 |
| 2026-10-16 | `2b76b21` | PR #135 / Issue #132 | 从 `allowances[]` 兜底 rolling reset | 零消耗无倒计时场景仍未放过 |
| 2026-10-18 | `c4194e0` | PR #205 / Issue #204 | `used==0` 且无倒计时视为合法空闲窗口 | 判定修完，热路径阻塞未动 |
| 2026-10-18 | `1471396` | PR #225 / Issue #223 | 同步预检（~630ms）改 SWR + 异步刷新 | 异步刷新与定时复查抢落盘 |
| 2026-10-20 | `4d353ce` | PR #297 / Issue #293 | auto/flex 分池 + 滚动免费窗口 | 分池后单池耗尽仍误伤整号 |
| 2026-10-20 | `84f475e` | PR #301 / Issue #298 | flex 耗尽无缝回落 auto | `bucketOnly` 判定只覆盖 flex 路径 |
| 2026-10-26 | `3ab2b09` | PR #429 / Issue #416 #417 | 引入 `cooldownUntil` 与 20s 短冷却 | 429 仍被 wrap 成耗尽错误 |
| 2026-10-26 | `ba60c88` | PR #432 / Issue #418 #422 #426 | 分块 250ms 节流 + 429 原地退避 2 次 | 自身不发突发了，出站码仍错 |
| 2026-10-27 | `96a55e1` | PR #471 / Issue #469 | 瞬时 429 → 503 overloaded | 只改出站，选号未认冷却号 |
| 2026-10-27 | `e3eef49` | PR #470 / Issue #469 | 选号纳入 `IsCoolingDown` 判定 | 号内收口，落盘竞态仍在 |
| 2026-10-28 | `7d9f896`→`c02c11c` | PR #478 #479 #480 #483 / Issue #476 | Kiro 独立额度与投影、豁免 Notion 探测 | 只有总量快照，无逐笔账本 |
| 2026-10-31 | `6fb9547` | PR #505 / Refs #381 | `liveQuotaPersist` 延迟落盘 | 快路径 `delete` 丢 pending 目录 |
| 2026-10-31 | `e49b9bc` | PR #545 / Refs #381 | `finishLiveQuotaRefresh` 统一收口 + 快路径补盘 | 未管凭证热重载提前清标记 |
| 2026-10-31 | `ee6c249` | PR #560 / Issue #552 #555 | 查证前保持耗尽 + wham 并发限 2 与重试 | 仅对 Codex 保号，非 Codex 另判 auth |
| 2026-11-01 | `094ce31` | PR #556 / Issue #537 | Kiro 请求级调用与积分明细 | 直吃 usage CSV 列名，字段错位 |
| 2026-11-01 | `c9229d1` | PR #558 / Issue #537 | 对齐 `magpie quota kiro --json/csv` 列 | 单位对齐了，跨月仍被 clamp |
| 2026-11-01 | `ee8240b` | PR #563 / Issue #537 | 模型名规范化 + SHA-256 过滤 + 多窗口分组 | 窗口切了，扣减仍是总剩余倒推 |
| 2026-11-01 | `3ab5cd6` | PR #564 / Issue #537 | 7 列宽度截断（纯展示） | 不涉账本正确性 |
| 2026-11-01 | `b8cdf32` | PR #566 / Issue #537 | 扣减制账本：`-X.XXXX` + before→after + 带内校准 | Kiro 专用，Zed 无余额接口 |
| 2026-11-01 | `adb8e3d` | PR #579 / Issue #572 | Zed 复用同一账本，$10.00/月纯扣减 | provider 分支靠 `||` 手工加 |
| 2026-11-05 | `7473156` `281ca59` | PR #648 / Issue #646 | 按 API Key 拆消耗，`cache_write_tokens` 入表 | Go 侧 `total_tokens` 仍未计该列 |
| 2026-11-16 | `f389b2c` | PR #682 | 替换测试里过期的硬编码周期时间戳 | 测试基线与真实计费周期耦合 |

---

## 7. 量化统计

统计口径命令（当轮实跑）：

```bash
cd /Users/mac/Code/notion-code-bridge
KW='quota|429|cooldown|credit|ledger|exhausted|billing_error|402'
git log -E --grep="$KW" -i --no-merges --pretty=%h | wc -l
git log -E --grep="$KW" -i --pretty=%h | wc -l
git log -E --grep="$KW" -i --name-only --pretty=format: | sort -u | grep -vc '^$'
git log -E --grep="$KW" -i --name-only --pretty=format: | sort -u | grep -v '^$' | grep -vc -E 'internal/web/dist|^docs/'
git log -E --grep="$KW" -i --pretty=%ad --date=short | sort | sed -n '1p;$p'
```

- 相关提交：46（非 merge），含 merge 提交 71（`test` 上表命令）
- 涉及文件：145 个去重路径，剔除 `internal/web/dist` 与 `docs/` 后 112（`test`）
- 首修到终修跨度：按 author date 归日 `2026-10-12` → `2026-11-16`，35 天；按 UTC 归一 `2026-10-12` → `2026-11-17`，36 天（`test` 两种归日各跑一次，差额来自 `f389b2c` 作者时区 `−0800`）
- 账本收敛跨度：`d644f98`（10-12）→ `adb8e3d`（11-01），按 author date 记录时区 20 天；按 UTC 归一 19 天（`d644f98` 作者时区 −0700，UTC 落 10-13，`test` 逐笔校验）
- 「同日返工」已双验：`6fb9547`（10-31 14:21 +0800）、`e49b9bc`（10-31 15:11 +0800）、`ee6c249`（10-31 23:32 +0800）换算 UTC 后仍全在 10-31，下文与时间线里的「同日」在两种口径下均成立（`test` `git log -1 --date=raw`）
- 核心账本文件非 merge 提交：17 次（`credit_status.go` + `kiro_quota.go` + `usage_joint.go` + `sync-kiro-quota.py`，`test`）
- 单文件维度：`credit_status.go` 6 次、`kiro_quota.go` 8 次、`scripts/sync-kiro-quota.py` 7 次（`test` `git log --oneline -- <file>`）
- 测试函数：88 个 / 7 文件，全仓 `internal/proxy` 测试文件 123 个（`test`）
- 实测失败率与代价：10 并发查额下 `1 ok, 4 errors`（`gh` Issue #552 日志）、剩 `~492` 仍锁 26 分钟（`gh` Issue #418 日志）、耗尽渠道首请求 `latency_ms` 510034 / 285623 / 261280（`gh` Issue #552）

---

## 8. 失效边界

- 权威接口依赖：整套「查证后才复权」的前提是上游肯给窗口。Zed 只给 `plan` 与 `ended_at`，`usage.model_requests` 恒 `0`，耗尽时才 `402`（`gh` Issue #572 实测响应），此时只剩自建扣减账本一条路。
- 校准带是经验常数：`rawWindowSum ∈ [0.5, 1.5] × measuredUsed` 才缩放（`read` `kiro_quota.go:521`）。上游一次性批量扣减或补记即落带外，账本静默退化为「只记估算值」，面板不告警。
- 口径尚未收口：Python 侧 `sync-kiro-quota.py:318`、`:437` 把 `cache_write_tokens` 计入 `total_tokens`，Go 侧 `kiro_quota.go:345`、`:381`、`:481` 未计；而计价换算在脚本侧 `sync-kiro-quota.py:805` 又把 `cache_write` 加进 `inp`（`read` 于 HEAD；`kiro_quota.go` 全文 659 行，无 `:805`）。同一账本两套合计口径，差异比例未实测。
- 阈值不可移植：20s 冷却、250ms 分块间隔、1500ms 退避、wham 并发上限 2、Perplexity Pro `200/周` 基线（`git` `860a7f8` Refs #304）均为该上游实测值。
- 测试与真实周期耦合：`f389b2c`（PR #682）只替换过期时间戳，根因是窗口断言写死绝对时间，下一个计费周期还会再腐。
- 无跨进程一致性：`liveQuotaPersist` 是进程内 map，Bridge 与 NewAPI 网关各持一份冷却（内存 `CooldownReasonQuotaLimit`，`read` `docs/pitfalls/05-launcher-and-operations.md:64`），两侧无对账，容器重启即清空（`gh` Issue #552 记录了 22:44:20 重启后清空的现象）。

## 9. 可迁移性标注

| 结论 | 换系统是否成立 | 成立到什么程度 |
| :--- | :--- | :--- |
| 瞬时限流与配额耗尽二分类，出站分 429→503 / 耗尽→402 / 能力不匹配→400 | 成立 | 任何配额型上游通用，纯协议语义，与具体阈值无关 |
| 负向状态未经查证不得被乐观恢复（凭证刷新 ≠ 额度恢复） | 成立 | 等价于状态机禁止无证据的恢复转移，跨语言跨存储适用 |
| read-through cache + 后台 revalidate 需「完成时统一收口落盘」 | 成立 | 只要同步读、异步 revalidate、定时复查三路并发写同一份持久态就会撞同类丢写 |
| 扣减账本 = 总额 − Σ(费率 × 量)，先按窗口边界切分再校准 | 部分成立 | 需上游至少给「周期总额」与「已用总量」两个可测点，否则退化为纯估算 |
| 请求数 / 底层步数 / 扣减额三量分离记录 | 成立 | 任何有 tool-use 多步推进的代理型链路都适用，与模型厂商无关 |
| 20s、250ms、1500ms、并发 2、[0.5, 1.5] 校准带 | 不成立 | 单上游实测常数，迁移必须重标定 |
