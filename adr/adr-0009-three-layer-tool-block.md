# ADR-0009 · 云端工具封禁落三层，危险名单永不豁免

- 状态：已采纳（2026-10-19）
- 来源簇：[subagent-boundary](../clusters/subagent-boundary.md)
- 收口：`c34c1a4`（PR #290 / Issue #289，8 files / +213 / −28）
- 尾修：`13cf1d8`（PR #352 / Issue #351，6 files / +86 / −4）、`dae0679`（PR #408 / Issue #403，6 files / +139 / −31）
- 关联题：q11 q12 q33 q34 q35

## 先说人话

云端自带一批工具能力，需要禁掉。只在提示词里写「你不许用」是没用的，模型照样会在正文里假装调用。

做法分三层同时拦：入口默认就是关的，每一轮都重新检测，客户端侧再把工具裁掉。

还有一条最容易漏：危险名单不能因为「这是自愈/重试路径」就放行。一旦开了这个口子，就会出现该拦的没拦、不该拦的反被误杀。

## 背景与约束

远端宿主自带工具声明，本地靠正文里的 JSON 执行动作。同一条「禁止云端子 Agent」的约束如果只落在其中一层，会被另一层绕过。

本簇实测过四类相反工单：误杀有效回合、误杀合法引用、漏放被禁云端子 Agent、拦截失败退化成空回复。

## 决策

封禁必须同时具备三层：入口默认关闭、逐轮检测重答、客户端工具集裁剪。

危险名单不参与任何自愈豁免，否则一个谓词兼两义会同时产出误杀与漏放。

## 落点

| 层 | 实现 | 位置 |
| :--- | :--- | :--- |
| 入口 | `proxy.cloud_agent_enabled` 默认 false，未开启直接 `403 cloud_agent_disabled` 且**不创建状态锁文件** | `config.go:94-97`、`cloud_agent.go:502-524`、挂载点 `main.go:232` |
| 逐轮 | 去掉 `if isPlainTextReply` 包裹与 `tooled &&` 前置，混排轮与非 tooled 轮一律先检测，续问上限 1→2 | `agent_thread.go:2144`、`:2148` / `:2076`、流式侧 `:1968` |
| 名单 | `isCloudSubagentToolName` 覆盖 `notion_spawn_session` 及三条 substring，并让自愈豁免对它失效 | `agent_thread.go:361`、`:400` |
| 白名单 | 只留 3 个内部工具（上下文压缩、历史检索、事件读取） | `agent_thread.go:394` |

尾修一：受限工具续问被上游 `400 UserValidationError` 时不再退化成空回复，改为返回脱敏 502 分类（现象是面板 500 空回复而网关日志 200）。

尾修二：同一封禁口径搬到 Word / M365 路由，清洗 4 类官方 CLI 身份前缀（HEAD 口径 `m365.go:1038`，提交态 @dae0679 为 `:818-862`）。

## 被否决的替代方案

| 方案 | 代价 | 为什么否决 |
| :--- | :--- | :--- |
| 删掉上游工具声明 | 影响面超出本问题 | 声明与实际可执行权分离，删声明不等于禁用 |
| 只在客户端拦 | 可被绕过 | 正文里伪造工具名仍会进入执行路径 |
| 整轮丢弃 | 丢用户内容 | 代价高于原地重答 |
| 只收紧提示词措辞 | 无确定性判据 | 与本库「文字约定最弱」的结论相右 |

## 防线

- `agent_thread_test.go:1297` 共 4 个 subtest，两条反向断言最值钱：`errored notion_spawn_session is never excused by self-recovery` 与 `local JSON tool call mentioning session-file in arguments without native tool is not falsely blocked`，再加 `intercepts notion_spawn_session even when tooled is false` 锁死分支回归。
- `main_test.go:706`：断言 403 + 锁文件 `os.IsNotExist` + 显式开启后才穿透到 `404 account_unavailable`。
- `agent_blocked_continuation_test.go`（64 行）：断言 `Kind=failed / Status=502 / ShouldRetry=false`，并禁止上游私有文案出现在客户端。
- 当轮实跑 `ok 1.279s` / `ok 0.489s` / `ok 0.516s` 均 exit 0，Python 侧 `Ran 23 tests OK`。

## 尺寸门禁（本 ADR 独有的反身危害）

拦截时要向模型发一段「你不具备哪些能力」的说明文案，这段文案本身占提示词预算。

`agent_thread_test.go:915` 断言 `len(agentThreadFollowUpHead) > 645` 即失败，实测 638 B（Sol 变体 631 B），加尾 339 B 合计 977 B，压在续轮总预算 120,000 B 以内。

口径分叉：文档写「≤ 641 UTF-8 字节」而可执行断言是 645，以断言为准。

## 失效边界

工具名单的具体项不迁移，`substring` 匹配集合会随上游工具命名腐化（未分类工具名的默认侧与腐化已在 q34 出题）。

## 可迁移模式

权限边界要落在「入口默认关 + 执行时逐次检测 + 客户端不可伪造」三层，且任何「自愈 / 重试 / 降级」豁免不得作用于危险名单。

等价于 RBAC 默认拒绝 + 网关鉴权 + 客户端裁剪三重，且 break-glass 路径不能顺带豁免高危动作。
