# ADR-0007 · 瞬时限流 / 窗口耗尽 / 永久耗尽三态分离，出站分码

- 状态：已采纳（2026-10-26 至 11-01 四刀收口）
- 来源簇：[quota-ledger](../clusters/quota-ledger.md)
- 收口：`96a55e1`（PR #471）改出站、`e3eef49`（PR #470）改选号、`ee6c249`（PR #560）补查证前保持耗尽、`adb8e3d`（PR #579）账本原语复用
- 关联题：q05 q31 q32

## 先说人话

「现在不能用」有三种：临时被限流（等 20 秒就行）、这个周期额度用完（要等重置）、彻底没额度了。以前三者共用一套状态，结果把一个还有几百额度余量的好账号锁了 26 分钟。

做法：三个状态各用各的字段，互不覆盖；对外的错误码也分三类，让客户端知道该不该重试。

还有一条同样重要：说「恢复了」之前必须真去查一次，刷新凭证、重启进程、时间到点，这些都不算证据。

## 背景与约束

上游同时存在三种「现在不能用」：瞬时限流、周期额度耗尽、无周期额度彻底耗尽。

本簇曾因三者共用一个错误值，导致误锁 26 分钟，而真实误锁时长其实是本地刷新周期决定的，与上游冷却无关（Issue #418 日志：剩 ~492 仍锁）。

## 决策

三态各自独立字段与语义，互不覆盖，并且负向状态未经权威查证不得被乐观恢复。

出站错误码按语义分三类，让上游客户端能正确决定是否重试。

## 落点

| 态 | 字段 / 语义 | 位置 |
| :--- | :--- | :--- |
| 瞬时冷却 | `cooldownUntil`（20s），不参与「耗尽」语义 | `account.go` 的 `applyQuotaInfo` 起 |
| 窗口耗尽 | `QuotaExhaustedAt`，受 `reset_at` 约束 | 同上 |
| 永久耗尽 | `PermanentlyExhausted`，只给无周期号，`info.Codex != nil` 不再误判为死号 | `account.go:1201` 起 |

出站三分类：真耗尽 `402 billing_error` + `x-should-retry: false`，瞬时限流 `503 overloaded_error`，套餐不匹配 `400 model_unavailable`，且「号在冷却」不算套餐不匹配。

号池运维口径入仓：周期性耗尽严禁手动 `status=2` 下架，靠启动 + 每 2 分钟巡检与到点自动复权（`AGENTS.md:55`、`docs/pitfalls/05-launcher-and-operations.md:63`）。

## 被否决的替代方案

| 方案 | 为什么不够 |
| :--- | :--- |
| 429 一律包成耗尽错误 | 把可恢复误判为永久，选号策略雪崩 |
| 凭证刷新就当作额度恢复 | 无证据的乐观恢复，本簇最隐蔽的回归 |
| 上游没给倒计时就判「数据矛盾」 | 证据缺失与证据矛盾是两件事，满血号会被降权 |
| 手动下架再手动上架 | 不可复现且与自动复权冲突 |

## 防线

7 个测试文件共 88 个 `Test`，关键四条：`TestIdleZeroUsedRollingWindowConfirmsUse`（#204 回归）、`TestIncompleteWithinLimitWindowCannotConfirmUse`、`TestCodexSyncTokenChangesFromDirKeepsExhaustedUntilLiveCheck`（#552）、`TestRefreshAccountQuotaSkipsDuplicateWhenAsyncInflight`。

当轮实跑 8 个具名用例 → 8 PASS / 0 FAIL / `ok 0.637s` / exit 0，另有 Python 侧 `Ran 5 tests OK`。

## 失效边界

1. 整套「查证后才复权」依赖上游肯给窗口。Zed 只给 `plan` 与 `ended_at`，`usage.model_requests.used` 恒 0，耗尽时才 402，此时只剩自建账本（见 ADR-0008）。
2. 阈值不可移植：20s 冷却、250ms 分块、1500ms 退避、wham 并发上限 2、某套餐 200/周 基线，均为单上游实测值。
3. 测试与真实计费周期耦合：`f389b2c`（PR #682）只是替换过期时间戳，根因是断言写死绝对时间，下个周期还会再腐（见 ADR-0011）。

## 可迁移模式

任何配额型上游通用，与具体阈值无关：瞬时限流与配额耗尽必须分态，负向状态不得无证据恢复。

等价于熔断器里的 half-open 语义：恢复必须由权威探测决定，而不是由本地时钟到点决定。
