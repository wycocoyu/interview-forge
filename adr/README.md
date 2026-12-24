# ADR 索引（从同一批真实故障里二次提炼）

与题库的区别：`questions/` 是「给候选人猜」，`adr/` 是「我自己该怎么定」。每篇 ADR 只记一个架构决策，带当年的真实落点、被否决方案与代价、防线到底钉在哪一层、以及这套做法换个系统还剩多少成立。

取证基准：素材仓 `notion-code-bridge` HEAD `678e919`，该仓已于 2026-12-24 从本机删除，代码归档在 `github.com/cocoyu-workspace/notion-code-bridge`。本目录所有数字与锚点引自 `clusters/` 六份已核证笔记，未新增未核行号。

## 目录

| 编号 | 决策 | 来源簇 | 关联题 |
| :--- | :--- | :--- | :--- |
| [ADR-0001](adr-0001-observe-before-tuning.md) | 5xx 埋点先于退避调参，四层同动而仓内只落客户端一层 | gateway-502-retry | q01 q14 q17 |
| [ADR-0002](adr-0002-committed-is-poisoned.md) | 提交即污染，重放资格从上游是否写脏推导 | gateway-502-retry | q02 q27 |
| [ADR-0003](adr-0003-two-overflow-classes.md) | 超限分两类：可丢弃历史 vs 固定开销，别给后者「压缩即可」的信号 | context-compaction | q07 q18 q20 |
| [ADR-0004](adr-0004-state-proof-atomic-write.md) | 状态与其证明同一写入口原子更新，恢复路径复用同一受限证明 | context-compaction | q08 q39 |
| [ADR-0005](adr-0005-unconfirmed-three-state.md) | 未确认发送拆三态 + 有界宽限 + 确定性幂等键 | session-resume-race | q03 q23 q25 |
| [ADR-0006](adr-0006-anchor-not-text.md) | 续接判据锚点化，客户端可控输入一律不可信 | session-resume-race | q04 q26 |
| [ADR-0007](adr-0007-quota-three-states.md) | 瞬时限流 / 窗口耗尽 / 永久耗尽三态分离，出站分码 | quota-ledger | q05 q31 q32 |
| [ADR-0008](adr-0008-deduction-ledger.md) | 无权威余额接口时改逐笔扣减账本，异步三路并发写统一收口落盘 | quota-ledger | q06 q28 q30 |
| [ADR-0009](adr-0009-three-layer-tool-block.md) | 云端工具封禁落三层，危险名单永不豁免 | subagent-boundary | q11 q12 q35 |
| [ADR-0010](adr-0010-ordered-scrub-pipeline.md) | 出站脱敏做成有序四段流水线，形状门禁先于清洗 | identity-scrubbing | q09 q10 q38 q41 |
| [ADR-0011](adr-0011-defense-tier-ordering.md) | 防线强度排序与断言自身腐坏的防治 | 横切六簇 | q13 q19 q36 |

## 怎么写一篇

固定七段，缺一段就不算决策记录：

1. 背景与约束（系统在链路里的位置、当时已知的硬事实）
2. 决策（一句话可反驳的表述）
3. 落点（文件、函数、提交与 PR，能回读）
4. 被否决的替代方案与代价（写清为什么不够，这是面试追问层）
5. 防线（确定性断言落在哪层，附当轮实跑过的用例名）
6. 失效边界（这套做法在什么条件下会塌）
7. 可迁移模式（换个系统还剩哪一句成立，等价物是什么）

## 用法

- 学习顺序：先读 `clusters/` 的时间线表看全貌，再读对应 ADR 看当时的取舍。
- 出题顺序：ADR 的第 4 段与第 6 段就是追问答案的原料。
- 新增决策时同步在表格登记来源簇与关联题号，别让 ADR 与题库脱钩。
