# A06 · 额度账本：先修单位与窗口，再修写序，最后才谈校准

- 对应题目：`questions/backend/q06-credit-deduction-ledger.md`
- 来源簇：`clusters/quota-ledger.md`（Issue #537 #558 #572 #646 · PR #556 #558 #563 #566 #579 #648 #505 #545）
- 取数口径：[A] `git log` 实跑 · [B] `git show` 实跑 · [C] 直读源码确认行号（行号均以素材仓 HEAD `678e919` 为准，不引提交态）· [D] 当轮实跑测试 · [E] 仅仓内文档或 Issue 记录，未复测。跳天类结论均括注归日方式（本仓 author date 混用 −0700 / −0400 / +0800 / −0800）

## 根因（题干没给）

「面板对得上但审计不了」是四层叠加，按真实修复顺序：

1. **单位层**。日志里的 `Quota=76689` 是网关内部计费单位，与上游 credits 不同量纲，首版直接当消费展示。同时明细表首版按 `timestamp` / `model` / `cached_tokens` / `client` 取列，上游真实列名是 `time` / `served_model` / `cache_read_tokens` / `agent` / `request_id`，取空之后主键退化为本地 SHA-1 合成（`git show c9229d1`），事后无法与上游对账。

2. **归因层**。一笔客户端请求对应多次底层步，必须按 `(account, session, model)` 且前一步 `stop_reason == tool_use`、步间隔 ≤ 600s 折叠成一个逻辑请求，才谈得上「这一笔扣了多少」（`read` `GroupKiroCallStepsIntoRequestsWithWindow` `kiro_quota.go:428`，`DefaultKiroStepGroupGapSeconds = 600` `:24`）。

3. **窗口层**。计费月重置后历史调用被新的 `allocated` 起算并截断，解法是先算 `windowStart = resetAt − 1 month` 再切边界，把窗口内与窗口外分两条链投影（`git show ee8240b`，`read` `KiroBillingWindowStartUnix` `kiro_quota.go:404`、`priorBoundary` `:504`）。

4. **写序层（并发丢数）**。同一份额度态被三条路径改写：请求路径同步查额、`RefreshAccountQuotaAsync` 后台 revalidate、`recheckExpiredCodexQuotaWindows` 定时复查。首版定时复查「先判过期 → 触发刷新 → 立即 `saveAccountFile`」，刷新还在网络里就落盘，旧态覆盖新态（`git show 6fb9547`）。`liveQuotaPersist` 延迟落盘之后又漏了缓存快路径，pending 目录被 `delete` 丢弃，同一天（`e49b9bc`，两笔均 +0800，换算 UTC 仍同属 10-31）返工收口成 `finishLiveQuotaRefresh(acc, refreshed)`（`read` `account.go:1361`）。

## 参考方案与取舍

| 方案 | 结论 | 依据 |
| :--- | :--- | :--- |
| A 只显示上游总剩余与已用 | 兜底可选，不作终态 | 0 改码且不会错计，但答不出「哪笔重」。价值在于：明细口径无法保证时，宁可退回 A 也不要猜 |
| B 纯 token 估算映射积分 | 只当无实测兜底 | 费率随模型漂移（`read` `kiro_quota.go:205` Opus 2.0x / Sonnet 1.3x / Haiku 0.4x，基准 `:19` 5.0 credits/1M 有效输入、缓存 0.5x、输出 5.0x），估算不可当实测用 |
| C 逐笔扣减账本 + 窗口切分 + 带内校准 | 选，终版 | 四位小数 `-X.XXXX`（`read` `RoundKiroCredits` `kiro_quota.go:224`）、`before → after` 逆推链（`:548` 起）、仅在 `rawWindowSum ∈ [0.5, 1.5] × measuredUsed` 带内缩放且残差补给首条（`:516-546`） |
| D 账本迁独立 DB 靠事务 | 拒 | 丢数来自写序而不是缺少事务原语，换存储仍会重现「先判过期再刷新再写盘」。代价是部署依赖与迁移 |
| E 全局互斥串行化写盘 | 拒 | 把丢数换成吞吐塌陷（阻塞周期全量刷新）。正解是完成时统一收口 + 增量叠加 |

结构可复用性的实证：Zed 上游完全不暴露余额（只给 `plan` 与 `ended_at`，用满才 402），直接把同一套账本原语接上，按 $10.00/月纯扣减（`git show adb8e3d`，`read` `scripts/sync-kiro-quota.py:922`）。代价是准入判定仍要逐 provider 加分支：`internal/proxy/account.go` 里 `acc.IsKiro()` 与 `acc.IsZed()` 各 7 行（合计 14 次出现），`internal/proxy/*.go` 内两符号非测试 24 行、含测试 29 行（`test` `grep -n` 行计数于 HEAD）。

## 三档判定

**初级答到哪算过**

- 说出「总剩余变化 ≠ 这一笔的消耗」，逐笔归因需要独立记录而不是倒推

- 知道客户端请求数与底层模型调用步数不相等

**中级答到哪算过**

- 会先按计费窗口切边界，再做投影，且要求「维度合计相等」的对账断言（provider 维 = 账号维 = 模型维，`TestJointProviderTotalEqualsAccountsAndModels` [D]）

- 要求 `request_id` 用上游原生 ID，否则去重、回溯与上游对账全失效

- 能说出失败模式对应的两处真实返工：列名错位（PR #558）与跨月 clamp（PR #563）

**高级答到哪算过**

- 指出校准是带内的，带外必须显式退化并暴露来源标记，而不是继续显示四位小数（`read` `kiro_quota.go:521` 判定，`usage_joint.go:52` 已有 `estimated` / `partial_estimated` / `upstream_reported` / `not_submitted` 来源枚举可复用）

- 指出同一字段在两条聚合路径口径不一致：`cache_write_tokens` 在脚本侧计入 `total_tokens`（`read` `sync-kiro-quota.py:318`、`:437`），Go 投影未计（`read` `kiro_quota.go:345`、`:381`、`:481`），而计价换算在脚本侧 `sync-kiro-quota.py:805` 又把它加进 `inp`（`read`；`kiro_quota.go` 全文仅 659 行，该页不存在 `:805`）。差异比例未实测，只能标 [E]

- 用类型约束防「null 当 0」：额度字段一律指针，`nil` 表示未测得而不是零消耗（`read` `KiroQuotaInfo` `kiro_quota.go:28` 起、`creditRemaining` 返回 `(v, ok)` `credit_status.go:940`）

## 追问链参考答案

**追问 1（边界）**

带外时完全不缩放，账本退化为「估算值直接展示」，与实测值在 UI 上同形，用户看不出口径。触发条件是上游一次性批量扣减或延迟补记，使估算合计远小于实测已用（低于 0.5×）或远大于（高于 1.5×）。

静默不告警是可辩护的（此时估算至少没被篡改），但缺一个「本轮未校准」的可见标记，属于可观测性缺口。更好的做法是把 `source` 字段透出到审计表并在合计不等时打门禁日志。

**追问 2（对比）**

- 支付流水对账：保留窗口切分 + 逐笔链 + 与总额校准 + 来源标记，扔掉「按时间 gap 折叠步数」（支付没有多步推进）

- 优惠券库存扣减：反过来，扣减应是原子的条件更新（DB 行锁 / `UPDATE ... WHERE remaining >= n`），账本只做事后对账，不该靠估算

- 缓存命中率统计：同型风险是两条聚合路径口径分叉。解法与本案一致——两侧必须共用同一个 canonical 化函数与同一条合计定义，否则出现 `cache_write` 这类字段一侧计入一侧不计入

**追问 3（取舍）**

选「显示为空（未测得）」。判据是这份数据驱动的决策是「加号还是换号」：把估算当实测会导致给未耗尽的号加额度、或漏给真耗尽的号补额度，两个方向的纠错成本都高于一次空值显示。

实现要求：未测得与 0 必须是不同类型（指针 / `Optional`），显示层与排序层都要分流处理，让一个号「额度未知」排在「额度确证充足」之后而不是并列（`read` `account.go:2661` 起分层 rank）。

## 防线落点（本仓实际做法）

- 纯函数层：`TestGroupKiroCallStepsIntoRequestsAndProjectCredits` 钉住折叠、缩放与余额链（`alloc=1000`、`measuredUsed=0.50`、估算合计 `0.41` → 缩放后合计 `0.5000`，最旧条 `before=1000.0`、最新条 `after=999.5`），当轮 PASS [D]

- 计数层：`TestJointPerplexityFailoverRecordsTwoAttemptsOneRequest` 钉住「切号 2 次尝试只记 1 个请求」；`TestJointProviderTotalEqualsAccountsAndModels` 钉住三维度合计相等，当轮 PASS [D]

- 持久化往返层：`Save` 在文件锁内比对磁盘字节，把 `unsaved` 增量重新叠加到磁盘态之上（`read` `usage_stats.go:525` 起），账号删除用单调时间戳避免先删后写倒序覆盖（`read` `usage_joint.go:110`）

- 脚本层：`scripts/test_sync_kiro_quota.py` 5 个用例含 `test_sync_zed_deduction_ledger` 与 `test_sync_multi_account_isolation_exhausted_attribution_and_reset_window`，当轮 `python3 -m unittest scripts.test_sync_kiro_quota -v` → Ran 5 tests / OK / EXIT=0 [D]

- 该簇共 88 个 `Test` 函数分布在 7 个文件（`test` `grep -c '^func Test'` 逐文件相加）

## 扣分点清单

- 用本地哈希合成主键替代上游原生 ID，事后无法与上游对账

- 计费周期断言写死绝对时间戳（真实返工：`f389b2c` PR #682 就是在替换过期的 `billingPeriodWindow` 时间戳 [A]）

- 缩放残差随手抹平，破坏 `before → after` 单调链

- 用「加锁」代替「写序收口」，说不清是哪两条路径在抢同一份状态

- 把 `null` 读成 `0`，让未测得参与排序与合计

- 声称账本已闭环，却不承认 `cache_write_tokens` 在两侧口径不一致（未实测差异比例）

## 可迁移性

「上游只给汇总、本地要出明细」的对账场景都可套这套四步：统一单位与主键 → 先切窗口再投影 → 逐笔链与总额做带内校准并标来源 → 多路径写同一持久态时把落盘收口到完成时刻。可以原样搬到支付流水、库存扣减与配额统计；必须按业务重标定的是费率表、折叠时间窗（本例 600s）与校准带（本例 [0.5, 1.5]）。
