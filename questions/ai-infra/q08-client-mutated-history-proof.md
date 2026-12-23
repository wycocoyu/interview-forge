# Q08 · 客户端自己改了历史，你还认得出是同一条会话吗

- 域：ai-infra

- 子类：上下文治理 / 状态机一致性 / 证据原子写

- 难度：初级答出「哈希校验会被合法改动打断」即过；中级答出「证明要绑定哪些维度、例外为什么不能只看内容」即过；高级答出「状态与证据的写入次序与并发窗口，以及回滚/恢复路径如何复用同一条证明」

- 来源簇：`clusters/context-compaction.md`（原始 issue/PR：#185 #217 #213 #215）

## 场景

网关（Bridge）把客户端会话绑定到一条远端有状态线程上，绑定靠哈希链做身份判定：

- 每轮请求进来，网关按消息序列算链式哈希（前缀链 + 非 system 会话链），链尾等于记录里的 `ConvHash` 就认定「还是那条线程」，只把增量提交上去 [C `internal/proxy/agent_thread_store.go:568-593`（`agentChain` / `agentChains`）]

- 会话哈希**故意**只取「用户文本 + tool 角色消息内容」，不哈希助手正文与工具调用参数 [C 同文件 `agentMessageDigest`，`:470` 起]

- 客户端侧存在一种**合法**的历史改动：原生 microcompaction 会把较早的 `tool_result` 正文原地替换成固定标记 `[Old tool result content cleared]` [C `internal/proxy/agent_thread_store.go:500`]

- 客户端还会做另一类合法改动：`/compact` 之后把整段历史换成「摘要 + 保留尾」（re-base）

## 现象

1. 升级到带原生 microcompact 的客户端版本后，网关把大量**正常连续**的会话判为「历史分叉」，报 `diverged`，于是每轮都重开一条新的远端线程：远端侧看不到此前上下文，本地已写文件在模型视角「消失」。

2. 第一版补救上线后（同一日；按 author 原偏移与 UTC 两种归日口径均成立），出现更隐蔽的现象：同一会话在**取消、重启、上一轮超时**之后偶发再次判 diverged；但把会话记录 dump 出来看，`ConvLen` 已经推进、`MicrocompactConvHash` 却还停在上一轮（或反过来）—— 两个字段不是一对。

3. 另一类误判：把「某个 tool 消息内容恰好等于清空标记」直接当合法压缩放行后，安全审计发现**助手回合里的工具调用名与参数被改过**也能通过（因为会话哈希本来就不哈希它们），一条完全不同的调用序列被伪装成「只是结果被清空」。

4. 三种改动（原生压缩、清空标记、re-base）在客户端侧都是合法的，网关必须各自给出可核验的证据，且**只能接受自己发出去过的那一条压缩**。

## 第一问（先猜根因）

- 为什么「链式哈希」在客户端会合法改动历史这件事上必然失效？

- 现象 1、2、3 各自最可能的根因是什么？给出区分现象 2 的两种可能成因（「字段写晚了一步」与「字段本就不该被这条路径改」）的观测办法。

- 你要为「清空标记」设计一条什么样的证明，才能既不中断正常会话、又不放过现象 3？

## 参考方案与取舍

| 方案 | 做法 | 代价 | 为什么选 / 不选 |
| :--- | :--- | :--- | :--- |
| A | 放宽哈希：忽略 tool 消息内容 | 零成本 | 否决：等于把整条历史身份交给最容易被改动的部分 |
| B | 只判「内容是否等于清空标记」 | 极低 | 否决：无法区分「真清空」与「换了工具调用的改写」（现象 3） |
| C | 额外存一份**专用证明**：逐条 ( digest, 清空后 digest )，并允许「仅 tool 内容变成标记」这一条例外 | 多一份哈希数组与持久化字段 | 选：例外收窄到可核验形状；但写入次序与原子性要单独收口 |
| D | 把证明刷新放在主逻辑返回之后（defer / 二次加锁 / 异步落盘） | 看似省事 | 否决：主逻辑已在锁内推进了 `ConvLen/ConvHash`，证明在第二次加锁时才刷新，存在两字段不一致的可观察窗口（现象 2 的真实来源） |
| E | 唯一写入口：历史与证明在同一个临界区内成对更新，旧证明快照保持不可变 | 要重构三处调用点 | 选：把「成对」变成结构性约束，回滚与恢复时拿到的一定是同一对 |
| F | 对旧版本遗留记录（没有证明）默认放行清空 | 兼容性好 | 否决：无法证明「清掉的是哪一条结果」，宁可由别的合法通道（re-base 识别）接管 |
| G | 恢复路径（上一轮结果未确认、被取消、超时）另写一份更宽松的判定 | 两份逻辑漂移 | 否决：恢复路径复用**同一条**受限证明，否则正常路径严、恢复路径松，例外面被反向撑大 |

## 防线

1. 证明必须绑定「不该变的维度」：内容摘要之外，还要覆盖工具调用身份与附件计数，使「仅清空」这条例外无法遮蔽别的改动 [C `internal/proxy/agent_thread_store.go:506-515` `agentMicrocompactDigest`]

2. 逐条严格匹配 + 至少一处变化：任一条既不等原摘要、又不等「标记版摘要」即整体判假 [C `...:544-566` `matchesMicrocompact`]

3. 旧记录不给例外：证明哈希与当前会话哈希不成对时直接返回 false [C 同函数首部判据]

4. 反伪造用例（两个过滤器均当轮实跑 [D]）：

   - `go test ./internal/proxy -run 'TestContextManagementMicrocompactRejectsToolCallForgery|TestAgentMicrocompactRequiresCurrentProof|TestAgentBindingMicrocompactContinuesSameThread|TestAgentBindingMicrocompactUnconfirmedFollowUpRecovery|TestAgentBindingMicrocompactAcceptedToolTurnIsNotResubmitted|TestAgentBindingHistoryUpdatePreservesSystemIndicesAndRollback' -count=1 -v` → exit 0，6 PASS / 0 FAIL，`ok 0.515s`

   - 加宽到含摘要校验与 Word 分类的 7 过滤器 `-run 'TestAgentSummaryRequiresCompleteBlock|TestAgentBindingMicrocompact|TestAgentMicrocompactRequiresCurrentProof|TestWordCompactableHistoryOverflow|TestWordFixedPartOverflow|TestM365OversizeHistoryRejection|TestContextManagementMicrocompact'` → exit 0，20 PASS / 0 FAIL，`ok 1.726s`

5. 相关测试文件体量：`agent_context_microcompact_test.go` 460 行（8 个 Test）、`agent_lifecycle_compat_test.go` 426 行（9 个 Test）[C `wc -l` + `grep -c "^func Test"`]

## 追问链

1. **边界**：这套证明要求证明数组与会话长度逐条对齐。如果客户端一次改了**两条** tool 结果、或把标记写进了非 tool 角色的消息，会怎样？如果客户端把改动**与新增消息混在同一轮**呢？

2. **对比**：换个系统 —— 数据库 WAL 与校验和、缓存 ETag 与版本、幂等消费的去重键、Git 的对象链。这些地方「状态」和「状态的证明」应该怎么落地才能不出现你说的第二种现象？

3. **取舍**：宁可错杀（重开线程、丢上下文）还是宁可错放（接受可疑改动、续到错误线程）？给出你的判定依据，并说明这条证明在哪个方向上是刻意收紧的。

4. **反例追问**：如果只能在主逻辑外面加一段 `defer` 来刷新证明（不方便重构调用点），你会补什么才能把它变正确？说清你要闭合的那个具体竞态，而不是说「加锁」。

## 扣分点

- 把现象 2 归因成「客户端乱改」，不去查自己两个字段的写入次序与临界区

- 例外只判内容相等，不绑调用身份/附件数，被「改写工具调用」绕过（现象 3）

- 为了让测试变绿而放宽判定（如给旧记录默认放行），把兼容当成品质保真

- 恢复路径另写一份宽松判定，造成正常路径与恢复路径的例外面不一致

- 声称「已原子」但说不出成对更新发生在哪一把锁的临界区里

- 只补单测，不给出能证明竞态确实存在过的观测点（dump 两个字段不成对的样本）
