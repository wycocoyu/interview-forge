# A26 · 参考答案：接管要内容证据，单看时间戳必错

> 对应题目：`questions/ai-agent/q26-cross-account-takeover-proof.md`
> 素材：`clusters/session-resume-race.md`（源仓已删除，[C]/[D] 引自簇笔记，本批未重跑）
> 行号口径：一律 HEAD `678e919` 工作树；标「提交态」的行为 Issue 当时的行号，非 HEAD

## 真实根因

- **双记录并存是 failover 的必然产物**：配额切号后同一 `clientKey` 在两个账号下各有一条记录，旧号记录还停在 `submitting`（簇 §3.8）。它不会再推进，但也不会自己消失。

- **更新时间戳不是版本**：写入时机不止一处（正常写历史会刷、断连标记会刷、读盘补齐也会刷）。单看 `UpdatedAt`，一条永不推进的旧记录完全可能比新记录「更新」。

- **历史长度也不是证据**：客户端恢复时会整段重放本地历史，长度不等于服务端记录；重放的长度可能更长（把不属于自己的历史带上）、也可能被截断。

- **换模型那一路不是体积问题**：Issue #264 现场为 `400 [bridge:too_large]` 连续 4 次，634,701 / 721,401 B 撞 170,000 B 预算（[E]）。真因是原生 GPT 会话切到网关注册模型后，历史里的工具名网关不认识，历史无法原样续接。

- **文档锚点已与实现脱钩**：复盘文档 `docs/pitfalls/03-session-and-recovery.md:12` 写的 `unacceptedHelperSuperseded`，全仓 Go 源码 `grep -rn "unacceptedHelperSuperseded" --include='*.go'` 零命中（[C][D]）。

## 为什么还漏

`c3f217f`（PR #134 / Issue #132，2026-10-16，`internal/proxy/agent_binding.go` +23 [A][B]）落的是**双判据**取代：`supersededByOtherAccountLocked`（`internal/proxy/agent_binding.go:842-858`，[C]）判「新号历史更长且哈希对得上」或「新号更新时间更晚」，才让旧记录被取代。

时间线「为什么还漏」列写的是：**双账号记录并存依赖哈希对得上**。

也就是说，第二条判据（更新时间更晚）是第一条判据失败时的兜底，它本身不带内容证据 —— 只要哈希对不上而新号恰好更晚，就会按时间戳接管。这是双判据退化成单判据的入口。

跨模型那一路另起两刀：`fc3b385`（PR #268）与 `f6ceb97`（PR #271），均 2026-10-19，同指 Issue #264 [A][B]。

- 历史命名空间工具兜底别名：`resolveHistoricalOpenAIToolAlias`（`internal/proxy/openai.go:522`，调用点 `:3200` / `:3226`，[C]）

- 接受 `replacement_history`，跳过切换前的 `additional_tools`

两刀之后仍有明写的边界：Issue #264 第 5 节写 Mode 2（客户端切换 + 远端部署）留待夜间批量部署，本簇终版验收只在本地 `127.0.0.1:18081`（[E]）；`compaction` 项未处理。

## 取舍结论（对应题干方案表）

| 方案 | 结论 | 依据 |
| :--- | :--- | :--- |
| A 按更新时间取最新 | 不选 | 写入时机不止一处，时间戳不是版本；错接管不可回滚 |
| B 双判据（长度 + 哈希，退回时间） | 选（本簇做法） | 真身 `supersededByOtherAccountLocked`（`agent_binding.go:842-858`，[C]）；但必须承认第二条是兜底，退化路径要单独测 |
| C 切号时清空旧账号记录 | 不选 | 把可诊断的双记录变成不可诊断的丢历史；且切号在途时清盘会打断热切 |
| D 世代号 + 条件写（CAS） | 值得补 | 本簇未做；它是唯一能让「取代」与「写入」互斥的结构，能消掉第二条兜底判据的退化 |
| E 接管收进同一候选收集器按类别分派 | 选（真身形态） | `rebindCandidate`（`agent_binding.go:1106`）+ `unacceptedTurnSuperseded`（`agent_binding.go:1177`），簇 §6.1 第 6 项 [C] |
| F 未知工具名改写成别名 | 选 | 真身 `resolveHistoricalOpenAIToolAlias`（`openai.go:522` [C]）；它治的是协议兼容，不是体积 |
| G 文档标识符进 CI grep 断言 | 选（门禁） | 反例已存在：文档写的名字全仓零命中（[C][D]） |

## 关键机制（终版可回读锚点）

- 跨账号取代：`supersededByOtherAccountLocked`（`internal/proxy/agent_binding.go:842-858`，[C]），判据为「新号历史更长且哈希对得上」或「新号更新时间更晚」

- 重绑候选与取代：`rebindCandidate`（`agent_binding.go:1106`）、`unacceptedTurnSuperseded`（`agent_binding.go:1177`），[C]

- 历史工具别名：`resolveHistoricalOpenAIToolAlias`（`internal/proxy/openai.go:522`，调用点 `:3200` / `:3226`，[C]）

- 被放弃辅助不 wedge 主会话：`TestAgentBindingAbandonedHelperDoesNotWedgeMain`（`internal/proxy/agent_title_test.go:314`，[C]）

- 跨渠道同构复制：`899f3e4`（2026-11-01，Issue #570 [A][B]）新增 `word_continuation_test.go` +308 行，复用同一套「保留提交前绑定」判据

- PR 归因权威口径：`gh api commits/<sha>/pulls`（[F]）。本簇曾把 `f6ceb97` 误标为 PR #268，实为 **PR #271**（merge `2a22ea1`，分支 `issue-264-compaction-item`）；`git merge-base --is-ancestor f6ceb97 2febe49` 返回 exit 1 才证伪（[D]）

## 三档判定

- **初级**：能说出「两条记录都在，要选一条」，并给出按内容而不是按时间的方向。
  典型不足：只答「取最新的」或「清掉旧的」。

- **中级**：能给出「内容证据 + 单调版本」的判据组合，并解释为什么时间戳不是版本（写盘时机不止一处、时钟与时区混用）；能指出换模型那一路的报错是协议兼容而非体积。
  加分：主动指出双判据里第二条是兜底，会退化成单判据。

- **高级**：能说出错接管与不接管的失效半径对比（错接管 = 跨会话串线，不可回滚；不接管 = 明确报错，用户可新开会话）；能补上世代号/CAS 消掉退化路径；能指出文档锚点腐坏属于可观测性问题并给出 CI grep 断言；能说明为什么 PR 归因必须走权威接口（squash 合入会让 ancestry 推断误判）。
  最佳表现：能主动交代本簇的验收边界 —— 终版只在本地回环地址验过，远端多副本留待后续，因此「零重启热切」的结论在多副本下未证。

## 追问参考答案

**1. 两条记录哈希都能对上**

- 退化：两条判据都成立，双判据退化成「谁更晚」，与方案 A 等价。

- 补的证据：分叉点之后的**新增消息身份**（本轮消息标识 / 客户端身份键 + 回合起点），或世代号。单靠历史哈希只能证明「同源」，不能证明「同一条在途意图」。

**2. 换到别处**

- 主从切换的 fencing token：拒绝「取最新时间戳」的理由是旧主仍可能写；fencing token 让存储侧拒绝旧世代的写。

- K8s leader election 的 lease 序号：lease 是**租约 + 序号**，不是时间戳比较；续约失败即让位，避免双主。

- 账号迁移双写窗口：双写期间两条记录都有效，靠「迁移版本号 + 内容对账」收敛，而不是靠时间。

- 共性：内容证据回答「是不是同一条」，单调版本回答「谁有权写」。缺一个就会双主或串线。

**3. 零重启热切 vs 要求客户端新开会话**

- 判据：热切的收益是体验连续，成本是双记录与接管判据的复杂度；新开会话的收益是语义干净，成本是历史引用能力丢失（簇 §3.9 明确「中断后直接回滚绑定另建新线程」会破坏「一个终端会话 = 一个上游线程」目标，Issue #11 验收第 1 条 [E]）。

- 改主意的观测指标：错接管计数（跨会话串线次数）与明确拒绝率。前者一旦非零，热切的收益就不再成立。

**4. 多副本下哪条先站不住**

- 「零重启热切」先站不住：多副本之间没有共享锁与共享 state 文件的写序保证，本簇的原子写只保单进程崩溃一致性，不保跨副本互斥。

- 其次是「更新时间更晚」那条兜底判据：跨副本时钟漂移会让它更不可靠。

## 实跑与凭据口径

簇笔记 §5.2 当轮实测（[D]，本批未重跑，源仓已删除）：

```bash
go test ./internal/proxy -run "TestAgentTitle|TestAgentThread" -count=1
go test -race ./internal/proxy -run "TestAgentInterrupted|TestAgentEdit|TestAgentTitle|TestHedgedPoll" -count=1
```

- 全量匹配：`ok notion-manager/internal/proxy 4.852s`；`-race`：`ok ... 4.354s`；匹配 57 个测试，exit 0

- 具名回归 7 条 `-v` 逐条 `--- PASS`，整批 `ok ... 1.474s`

- 文档锚点零命中的核对命令（[C][D]）：`grep -rn "unacceptedHelperSuperseded" --include='*.go'`，无输出

- [E] 清单（未复测，不得当事实外推）：`too_large` 连续 4 次、634,701 / 721,401 B（Issue #264）；977,986 tokens、2,477,477 B、`total_ms=44308`、`polls=17`（Issue #264 收尾评论）；Mode 2 远端未回归、终版验收只在 `127.0.0.1:18081`

## 扣分点

- 用「取最新时间戳」当唯一判据，不区分「最新写」与「最新有效」

- 用清空旧记录消除双记录，把可诊断状态变成不可诊断状态

- 接管证据不含内容哈希，允许跨会话串线

- 把「工具名不认识」当体积问题处理，不看协议兼容性缺了哪一层别名

- 结论里的提交 / PR 归因不跑权威接口核验，靠 merge commit 或消息括号编号推断

- 依赖复盘文档的函数名定位实现，且不设可执行的锚点校验

## 可迁移性

一句话：只要「同一逻辑对象在两个存储位置各有一条记录」且「取代只靠时间戳」，错接管就一定会发生；换主从切换、leader election、账号迁移双写同型，内容证据 + 单调版本是通用解。
