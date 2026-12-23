# A08 · 参考答案：状态与证据必须成对落地，例外要绑满身份维度

对应题目：`questions/ai-infra/q08-client-mutated-history-proof.md`（来源簇 `clusters/context-compaction.md`，#185 #213 #215 #217）

## 真实根因（三种改动是三条独立例外，不是一个）

### 根因 1 · 会话身份链把「内容」当身份，客户端却会合法改内容

网关的会话链只取用户文本与 tool 消息内容做摘要（`agentMessageDigest`，`internal/proxy/agent_thread_store.go:470` 起 [C]），链式聚合见 `:568-579` [C]。

客户端侧存在两类**合法**改动，都会打断这条链：

- 原生 microcompact：把较早 `tool_result` 正文原地替换为 `[Old tool result content cleared]`（常量 `agent_thread_store.go:500` [C]）

- `/compact` re-base：整段历史换成「摘要 + 保留尾」（走另一条例外：`verifyClaudeCompaction`，`agent_compaction.go:302` [C]）

现象 1 就是把第一条当分叉：绑定的线程被丢弃、每轮重开新线程。

### 根因 2 · 例外一旦只看内容，就能被改写冒充（现象 3）

因为会话摘要**故意不含**工具调用名与参数，「内容等于清空标记」不足以证明只发生了清空。

终版做法是给例外单独做一套摘要，把身份维度全绑进去 [C `agent_thread_store.go:502-515`]：

- `agentMicrocompactDigest` 对 ( `agentMessageDigest` , `ToolCalls` , `AttachmentCount` , `ToolAttachments` ) 再取一次 SHA-256

- 注释写明动机：让清空这条例外「不能遮蔽另一次工具调用或缺失的附件」

- `agentMicrocompactHistory` 对每条 `tool` 消息同时存两份摘要：原样 `Digest` 与「替换成标记后的 `ClearedDigest`」（`:517-528` [C]）

判定函数 `matchesMicrocompact`（`:544-566` [C]）的收紧点：

- 前置：`Microcompact` 条数必须等于 `ConvLen`，且 `MicrocompactConvHash == ConvHash`，否则直接 false

- 逐条：命中 `Digest` 则跳过；否则必须同时满足「`Role == "tool"` + 内容等于标记 + `ClearedDigest != ""` + 摘要等于 `ClearedDigest`」

- 收尾：必须**至少一处发生变化**（`changed`）才算一次合法压缩，全等返回 false

- 旧记录不放宽：判据注释「Legacy records cannot prove which result was cleared」

### 根因 3 · 状态与证据分两次写，留下可观察的错位窗口（现象 2，本簇最硬的一刀）

首版例外（`44af224`，2026-10-17 14:50:06 [B]）把证明刷新写在 `beginKeyed` 返回后的 `defer` 里：主逻辑在临界区内推进了 `PrefixLen/ConvLen/ConvHash`，`defer` 再**第二次**去抢 `store.mu` 写 `Microcompact/MicrocompactConvHash`。

于是存在一个窗口：历史已前进、证明还是上一轮的（或相反），下一轮 `matchesMicrocompact` 前置判据失败 → 又退回现象 1。

终版（`a027967`，同日 15:03:59，按 author date 记录时区 -0400 归日 [B]）：

- 抽唯一写入口 `setConversationHistory`（`agent_thread_store.go:534-543` [C]），历史四个字段与证明数组在同一次持锁中成对更新

- 注释两条硬约定：调用方必须持 `store.mu`（或正在构造未发布记录）；**新的证明切片保持 `Prev` 快照不可变**，供回滚与恢复使用

- 删除 `defer` 刷新；重放分支补一句「Existing proof is immutable until history advances」（[B] diff）

- 恢复路径不另写宽松判定：`7730081`（同日 14:57:10 [B]）让未确认回合的替代判定复用同一条 `matchesMicrocompact`，注释明确「This only authorizes the transcript probe; it does not assume submission failed」

同日（按 author date 记录时区归日；改按 UTC 归一同样落在 2026-10-17）还有两条相关收口 [B]：`0afc514` 引入 Raw / Projected / Effective 三套摘要序列（`docs/context-management.md` 写明「older conversation hash alone is insufficient」，并补 `anthropic_context_history.go` +184 行）；`b56ecbe`（16:35 EDT）把「摘要侧线空正文」与「缺读源证据」分成两类失败；`208872c`（18:01 EDT）再加摘要形状门禁。

证据链主线五连（均 -0400 原偏移）跨 3h11m09s（14:50:06 → 18:01:15），全部经 PR #217（merge `d46cf07`，2026-10-18）落地 [A][B]。

> [!NOTE]
> 口径提醒（已按 #15 用 `git show -s --date=raw` 复测修正，作者上一稿此处写错过）：本仓 author offset 确实混用（集合内 `-0400` 24、`-0700` 9、`+0800` 7、`+0000` 1），但 `0c9ff91` / `4643a52` / `0afc514` 的原始偏移也是 **-0400**，不是 +0800 —— 它们看上去跳到 10-18，是因为本机 TZ 为 +0800 而 `--date=iso-local` 按本地区渲染。按 author 原始偏移归日，2026-10-17 当日集合内命中 **10 笔**（`0c9ff91` 14:02:22 → `208872c` 18:01:15，跨 3h58m53s；上一稿写 7 笔，漏了同集合的 `e28bb2e`、`67fddb0` 与 docs-only 的 `3853001`，已按 #31 核证补齐）；再加不命中六词 `--grep` 集合、但同批 PR #217 的 `b56ecbe`（16:35:58）则为 **11 笔**，按 UTC 归日同批全部落在 2026-10-17（18:02:22Z → 22:01:15Z），“同一天”在两种口径下都成立、不反转 —— 返工密度统计请用 `--date=raw` 取 epoch 再归一：`--date=short` 用提交自身偏移，`--date=iso-local` 会被本机 TZ 改写。

## 摘要有效性（现象 4 的第三条腿）

当轮实跑证据 [D]：`go test ./internal/proxy -run 'TestContextManagementMicrocompactRejectsToolCallForgery|TestAgentMicrocompactRequiresCurrentProof|TestAgentBindingMicrocompactContinuesSameThread|TestAgentBindingMicrocompactUnconfirmedFollowUpRecovery|TestAgentBindingMicrocompactAcceptedToolTurnIsNotResubmitted|TestAgentBindingHistoryUpdatePreservesSystemIndicesAndRollback' -count=1 -v` → exit 0，6 PASS / 0 FAIL，`ok 0.515s`；加宽 7 过滤器 → 20 PASS / 0 FAIL，`ok 1.726s`（与 q08 防线段同一命令同一结果）。

- `validSummaryReply`（`agent_compaction.go:224-232` [C]）：剥掉 `<analysis>` 草稿块后，要求第一个 `<summary>` **闭合且内部非空**，周围散文允许存在

- 门禁落点（`agent_thread.go:2063-2069` [C]）：在**记录摘要证明之前**、也在向客户端吐内容之前判；空正文走 `ErrEmptyResponse`，其余走 `summary_invalid`，并 `turn.failed(maxSeq)` 且不自动重发

- 归一化必须与客户端格式化严格对称：`normalizeSummary` 原地解包标签（对应客户端 `formatCompactSummary`），另记 `AuxSummaryLen` 供脚注容忍 [C `agent_compaction.go:238`、`:277`]

- 被否决方案一：把校验并入 `normalizeSummary` / `summaryDigest`，注释直接写「must not be folded into」（续接回合故意携带无标签文本）[C `:220-223`]

- 被否决方案二：硬编码某个 Hook 的统计文案正则，改成结构性剥离 `\n----\n` 之后 ≤ 2048 字符且不含 `<summary>` 的脚注 [C `:264-275`]

- 一次门槛过宽的返工：`208872c` 的门禁最初对所有压缩摘要请求生效，`34eec44`（2026-10-18 [B]）收窄为仅当该轮挂了源附件（`turn.currentSource() != nil`）才校验

## 方案取舍结论（题表第四列的答案）

| 方案 | 结论 | 理由与依据 |
| :--- | :--- | :--- |
| A 放宽哈希忽略 tool 内容 | 否决 | 等于把整条历史身份交给最易变部分，所有合法与非法改动都不可区分 |
| B 只判内容等于标记 | 否决 | 会话摘要本来就不含工具调用名与参数，所以现象 3 可直接绕过 |
| C 逐条双摘要专用证明 | 选 | 把例外收窄到可核验形状 [C `agent_thread_store.go:502-527`]；代价是多一份数组与持久化字段，且写入次序需单独收口（见根因 3） |
| D 主逻辑返回后刷新证明 | 否决 | 历史字段已在临界区内推进，证明在第二次加锁时才写，形成两字段不一致的可观察窗口 —— 这就是现象 2 的真实来源，`a027967` 删的就是这段 `defer` |
| E 唯一写入口 + 旧快照不可变 | 选 | 把「成对」从约定变成结构约束 [C `agent_thread_store.go:534-543`]，回滚与恢复拿到的必是同一对 |
| F 旧记录默认放行 | 否决 | 无证明即无法证明「清掉的是哪一条」，宁可在 `matchesMicrocompact` 前置判据处直接 false [C `:544-546`] |
| G 恢复路径另写宽松判定 | 否决 | 正常路径严、恢复路径松会把例外面反向撑大；`7730081` 的做法是复用同一条证明 |

## 三档判定

- **初级**（算过）：能说出现象 1 的根因是「身份链假设客户端不改历史」，并给出例外要收窄到「只有 tool 正文变、且变成已知标记」的方向。

  常见不足：主张改成忽略 tool 消息或干脆全量重传，等于放弃会话身份。

- **中级**：在初级之上，(1) 指出现象 3 来自「例外只比内容」，必须把调用身份与附件数绑进例外摘要；(2) 指出现象 2 是写入次序问题，要求状态与证据成对更新；(3) 能说出旧记录应当**不放宽**（可观测代价是多走一次重建），而不是默认放行。

  常见不足：把 (2) 答成「加锁就行」，说不出哪两个字段、哪一段临界区。

- **高级**：在中级之上，任答其一并给代价：

  1. 主动要求恢复/回滚路径复用同一条证明（本簇真实现场就是 `7730081` 单独补刀），并指出「正常路径严、恢复路径松」会让例外面反向撑大

  2. 主动提出「至少一处变化」这个收尾条件：全等必须判 false，否则未压缩的重放会被当成合法压缩吞掉

  3. 区分三条例外通道（清空标记 / 原生压缩 re-base / 服务端自行压缩），并指出它们各自的证据不同 —— 本簇把第三条做成了「检测到远端压缩标记后下一轮补发协议上下文」（`markNotionCompacted` / `needsResendContext`，`agent_thread_store.go:194-217` [C]）

## 追问答案（对着题目追问链）

1. **一次清两条 / 标记写进非 tool 角色 / 与新增消息混轮**：

   - 清两条允许（逐条判，任一条命中 `ClearedDigest` 即可，`changed` 只要求至少一处）

   - 写进非 tool 角色直接判 false（判据里 `m.Role != "tool"` 即整体拒绝）[C `agent_thread_store.go:559`]

   - 与新增消息混轮时，`len(ns) < ConvLen` 与条数对齐仍成立，但新增轮次的摘要必须逐个新算，只要有一条既不等原摘要也不等标记摘要就判 false；这条例外的**适用范围只有非 system 会话链** —— 前缀链在 `matchLocked` 里要求 `full[rec.PrefixLen] == rec.PrefixHash` 全等，无例外 [C `internal/proxy/agent_thread_store.go:628-636`]

2. **换个系统怎么改**（结论都成立，与 LLM 无关）：

   - WAL / 快照：记录与其校验和必须同事务写；本簇的 `defer` 二次加锁等价于「先提交数据、后异步补 CRC」，中间窗口就是故障面

   - 缓存 / ETag：如果允许「表示层改写但语义等价」（压缩、脱敏、格式化），必须额外存改写前后的双摘要（本簇 `Digest` + `ClearedDigest`），否则等价改写会被当成新版本冲突

   - 幂等消费去重键：去重键要绑「不该变的维度」（消息 ID / 调用身份），只绑载荷内容就会出现本簇现象 3 —— 换了载荷但保留可匹配形状被误判为同一事件

   - Git 对象链：链式哈希天然不可局部改写，因此它把「改写」强制升格为「新 commit」；本簇选择给例外做双摘要，而不是要求客户端不改写，因为客户端行为不受控

3. **宁可错杀还是错放**：本簇选**错杀**（重开线程只是丢上下文，可补救；错放会把增量提交到错误的远端线程，污染不可逆）。收紧方向体现在两处：旧记录一律 false、必须至少一处变化。

   代价要说明：错杀率会随客户端版本上升而放大，所以必须配埋点把「判 diverged 的原因」分开计数（本簇对应 `Kind: "diverged"` 与 `summary_invalid`、`source_unavailable` 各自独立分类 [C `agent_recovery.go` 失败映射、`agent_thread.go:2068`]）。

4. **只能加 defer 不改调用点，怎么补**：唯一能把竞态闭合的办法是让两个字段的更新发生在**同一次持锁**内 —— 即把 `defer` 里的刷新前移到主逻辑持锁处（等价于 `setConversationHistory`），或让读取方在读到「历史前进但证明落后」时判定为不可信并走重建；只加一层锁或只加 `saveLocked()` 都不闭合，因为问题不是原子落盘而是**两个字段跨临界区更新**。

## 扣分点

- 把现象 2 归因给客户端乱改，不查自身两个字段的写入次序

- 例外只判内容相等，不绑调用身份/附件数（现象 3 直接被绕过）

- 为让测试变绿给旧记录默认放行，把兼容当品质保真

- 恢复路径另写一份更宽松的判定，与主路径不一致

- 声称「已原子」却指不出成对更新发生在哪把锁的临界区

- 漏掉「至少一处变化」的收尾条件，把未压缩的重放当合法压缩

- 无观测点：没有 dump 出两个字段不成对的样本，就直接断言「已修好」

## 可迁移性一句话

只要「状态」与「状态的证明」可能分两次写，就一定存在被观察到的错位窗口 —— 收口办法永远是**唯一写入口 + 例外绑满身份维度 + 旧数据不放宽**，与是不是 LLM 上下文无关。
