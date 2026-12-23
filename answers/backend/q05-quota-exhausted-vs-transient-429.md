# A05 · 配额耗尽与瞬时限流：错配的是「恢复源」，不是重试次数

- 对应题目：`questions/backend/q05-quota-exhausted-vs-transient-429.md`
- 来源簇：`clusters/quota-ledger.md`（Issue #418 #469 #552 · PR #429 #432 #470 #471 #505 #545 #560）
- 取数口径：[A] `git log` 实跑 · [B] `git show` 实跑 · [C] 直读源码确认行号（行号均以素材仓 HEAD `678e919` 为准，不引提交态）· [D] 当轮实跑测试 · [E] 仅仓内文档或 Issue 记录，未复测。跳天类结论均括注归日方式（本仓 author date 混用 −0700 / −0400 / +0800 / −0800）

## 根因（题干没给）

四条独立破口，缺一条都会复发：

1. **错误值合一**。`ErrQuotaExhausted`（`read` `internal/proxy/notion.go:28`）同时承载上游 HTTP 429、402、401 与流内 `error_code: rate_limit`（`read` `perplexity.go:3022`、`:3728`）。故障转移分支只看这一个哨兵值就调 `MarkInferenceUnavailable`（`read` `account.go:1155`），于是「等 20 秒」与「等 7 天」共用一条处置路径。

2. **恢复源错配**。锁号后的复权只认 API 查证（`read` `account.go:991` 注释 Recovery only happens when RefreshAll confirms isEligible=true via API；同一约束在 `:998` 的 `[quota]` 日志尾串里写作 recovery via API re-check only，那是日志串不是注释），而这类全量查额只在周期刷新里跑，所以误锁时长实测约 26 分钟，与刷新周期同量级、与上游真实冷却期无关（`gh` Issue #418 时间线）[E]。

3. **反向故障是乐观恢复**。`syncTokenChangesFromDir` 见到磁盘新 token 就清 `QuotaExhaustedAt` / `PermanentlyExhausted`，随后的查额又在 10 并发下 4/5 超时（`1 ok, 4 errors`），确证耗尽的号被放行（`gh` Issue #552 日志 + `git show ee6c249`）。

4. **选号谓词与出站映射是两处**。瞬时 429 的出站码修成 503 之后，选号侧仍会把「唯一 Max 号正在冷却」误判成「该套餐不支持此模型」，回不可重试的 `400 model_unavailable`（`git show e3eef49`，`read` 冷却号跳过 `perplexity.go:1441`）。

## 参考方案与取舍

| 方案 | 结论 | 依据 |
| :--- | :--- | :--- |
| A 429 盲重试不查额 | 拒 | 真耗尽（`remaining_pro:0` / `quota_exhausted`）重试只加深上游风控。实现里显式排除这两种响应体，其余才退避（`read` `perplexity.go:2989-3010`） |
| B 号锁时长改成固定 20s | 部分采纳，但不是「改常量」 | 20s 是 Perplexity 并发风控的实测值（`read` `anthropic.go:1619`、`:1665` 的 `SetCooldown(20 * time.Second)`），且必须挂在与「配额耗尽」不同的状态位上，否则等价于把锁死时间改短 |
| C 耗尽一律改 503 让客户端退避 | 拒 | 终态失败可重试 = 无效流量放大。真耗尽必须 `402 billing_error` + `x-should-retry: false`（`read` `upstream_errors.go:32-38`） |
| D 号内拆三态 | 选，终版 | `cooldownUntil`（临时，`read` `account.go:286`/`:302`）+ `QuotaExhaustedAt`（受 `reset_at` 约束）+ `PermanentlyExhausted`（只给无周期号，`read` `account.go:1201` 起 `isFree` 判定，`info.Codex != nil` 不再误判死号） |
| E 状态迁独立 DB / Redis | 拒 | 号池 < 20 的单机进程，代价是部署依赖与冷启动迁移；真正缺的是写序收口，不是事务原语 |
| 附加被拒：给 `syncTokenChangesFromDir` 加全局锁串行化 | 拒 | 会阻塞周期 `RefreshAll`，把丢数换成吞吐塌陷。改法是「查证前保持负向态 + 异步补查」（`git show ee6c249`） |

落盘侧的配套一刀：`liveQuotaPersist` 延迟落盘（`git show 6fb9547`）在缓存快路径把 pending 目录直接 `delete` 丢掉，同一天的 `git show e49b9bc`（两笔均 +0800，换算 UTC 仍同属 10-31）收口成 `finishLiveQuotaRefresh(acc, refreshed)`（`read` `account.go:1361`），只有真刷新成功才消费落盘意图。

## 三档判定

**初级答到哪算过**

- 说出 429 是速率/并发维度的临时信号，配额是周期维度的终态信号，两者恢复时长差 2~3 个数量级，不能共用一个错误值

- 能说出「锁号前应该再查一次权威接口」

**中级答到哪算过**

- 指出「26 分钟」由本地刷新周期决定而非上游窗口决定，这是恢复源错配，不是重试次数问题

- 说出恢复只能由权威接口确认，且负向状态的清除必须有查证凭据（乐观恢复是第二类事故）

- 能把出站语义与故障性质对上：终态失败不可重试，临时失败可重试并带 `Retry-After` 类信息

**高级答到哪算过**

- 拆出三层各自的漏洞：出站码映射、选号谓词、并发落盘时序，并说明任一层单独修都会留下另一条复发路径（真实序列是 4 刀：PR #429 → #432 → #471 → #470）

- 指出查额自身的自指风险：误锁与漏锁同源于查额不可靠，所以必须限并发（`read` `codex.go:30-32`、`:693` 并发 2 + 502/503/504 重试）并在查不到时保持保守态

- 能区分「降低误判率的工程手段」与「修根因」：分块节流 250ms 与退避 1500ms×(n+1)（`read` `perplexity.go:35`、`:36`）只是让 429 更少出现，不改变分类错误本身

## 追问链参考答案

**追问 1（边界）**

仍需临时冷却。周期剩余额度与并发速率是两个正交维度，本案例正是「剩 ~492 仍被 429」（`gh` Issue #418）[E]。查额会在三种条件下放大故障：

- 查额与业务请求共用出口代理，互相排队（实测 15s 超时）[E]

- 查额无并发上限（原 10 并发打同一代理，5 号 4 超时）[E]

- 查额结果与写盘竞态，旧态覆盖新态（PR #505 → 同日 PR #545 返工，按 author date 记录时区与 UTC 均同属 10-31）[B]

**追问 2（对比）**

- RPC 网关：429/503 走熔断器 half-open，复权由探测请求确认；配额维度直接 fail-fast 不进重试池

- 消息队列：broker 429 → 退避重投可恢复；订阅配额用尽 → 停止拉取并等周期边界，禁止无限重投堆积成假故障

- 关系库：连接池耗尽是容量信号（等待/扩池），lock wait timeout 是并发冲突信号，两者都不得映射成「数据库不可用」

原样可搬：三态模型、恢复需权威确认、可重试性与故障性质绑定。必须重标定：20s、250ms、1500ms、并发 2（全部是单上游实测常数，[E]）。

**追问 3（取舍）**

判据是两侧代价可测：误锁一个号 = 该档吞吐 -1/13 且用户可见变慢；漏锁 = 用户白等 260~510s 再吃 429/500，并占住并发槽位诱发其他号过载（`gh` Issue #552 日志）[E]。

结论：有确证证据时宁快不拖（立即判耗尽、快速失败）；证据不足或查证失败时宁短不误长（20s 短冷却 + 切号），长时锁定只留给有明确周期边界的耗尽。度量口径：误锁率 = 「`[quota-live] eligible` 后仍出现 `[quota] exhausted` 的事件数 / 全部禁用事件数」，两条日志前缀可直接 grep 出比值（`read` `anthropic.go` 日志点）。

## 防线落点（本仓实际做法）

- `TestCodexSyncTokenChangesFromDirKeepsExhaustedUntilLiveCheck`：投递新凭证后未经查证的耗尽号不得复权（`git show ee6c249` 新增，当轮 PASS [D]）

- `TestRefreshAccountQuotaSkipsDuplicateWhenAsyncInflight` / `TestRefreshAccountQuotaStaleEligibleRefreshesAsyncWithoutBlocking`：查额去重且不阻塞热路径（`git show 1471396`，当轮 PASS [D]）

- `TestCodexWhamUsageRequestRetriesTransientFailure`：查额自身可失败可重试（当轮 PASS [D]）

- 出站可重试性由 `upstream_error_class_test.go` 11 个用例钉住（`read`/`test` [C][D]）

- 埋点分四层：`[quota-live]`（查证结果）、`[quota]`（处置动作）、`[rate-limit]`（临时冷却）、`[refresh]`（落盘），误锁可直接对比前两条是否矛盾

## 扣分点清单

- 只答「加退避重试」，给不出重试上界与被排除的响应体信号

- 把 402 改成 503 当终解，导致真耗尽变成客户端重试风暴

- 声称复权靠窗口，实际仍靠定时器，没读锁号注释里的 recovery via API re-check

- 只修出站码不修选号谓词，冷却号被判成套餐不支持

- 忽略号状态是「内存 + 磁盘」双写、且有三条并发改写路径

- 把 20s / 250ms / 1500ms 当普适常数搬走，不做重标定说明

## 可迁移性

「临时失败与终态失败分离，且负向状态的清除必须由权威信号确认」这条不依赖具体上游、语言与存储，可原样用于 RPC 熔断、MQ 重投、连接池与限流器；本簇的 20s 冷却、并发上限 2、退避时长属于单上游实测常数，换系统必须重标定。
