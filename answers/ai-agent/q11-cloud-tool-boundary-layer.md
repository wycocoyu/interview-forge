# A11 · 云端工具与本地子 Agent 的边界，该收在哪一层

> 对应题目：`questions/ai-agent/q11-cloud-tool-boundary-layer.md`
> 事实来源全部可在 `/Users/mac/Code/notion-code-bridge`（HEAD `678e919`）复现；[A]-[F] 口径沿用簇笔记，行号一律 HEAD 口径。

## 标准根因（三层各漏一次）

- **层位错**：约束写在提示词层 = 把执行权交给模型自评。桥接层只能占 `user` 角色，远端服务端的根 `system` 提示词与工具声明在多轮后压过单轮指令，「除非用户显式要求云端」这个例外必然被模型自己解释掉。
- **分支错**：运行期拦截确实加了，但挂在 `if isPlainTextReply` 里、还带 `tooled &&` 与「只续问一次」的条件。同一轮「先调云端原生工具 + 再吐本地 JSON 工具调用」时 `isPlainTextReply == false`，整块判定被跳过；`tooled == false` 的纯文本轮同样不检。
- **暴露面错**：直连远端宿主的 `/v1/cloud-agent` 启动即无条件挂载，等于在请求路径之外留了一条常开旁路。

三处分别由 `156cc3b`（PR #71 / Issue #69，2026-10-14，6 files +74/−4 [B]）、`1c10be6`（PR #158 / Issue #156，3 files +119/−7 [B]）、`c34c1a4`（PR #290 / Issue #289，8 files +213/−28 [B]）依次收口。

## 取舍结论（对应题干方案表）

| 方案 | 结论 | 依据 |
| :--- | :--- | :--- |
| A 只收紧措辞 | 不选为主力 | 判定权仍交模型：`350af36`（PR #156）把 `Local vs Cloud` 改成 `Local Only`（现 `internal/proxy/tools.go:558` [C]），多轮后仍翻案；头尾包装受 645 B 断言约束（`agent_thread_test.go:915` [C]），禁令写不下 |
| B 删上游工具声明 | 不可行 | 桥接层只能占 `user` 角色，根提示词与工具清单由服务端注入（约 27k / 25 条，[E] 未复测） |
| C 运行期逐轮检测 + 原地重答 | 选（主力） | 唯一拦在交付之前；代价是每轮最多多 2 次重问（`agent_thread.go:2076`、`:2148` [C]） |
| D 入口默认关 | 选（与 C 叠加） | `config.go:94-97` 默认 false，未开启直接 `403` 且不建锁文件（`cloud_agent.go:502-524` [C]），治的是请求路径之外的常驻旁路 |
| E 客户端裁剪工具面 | 必要但不充分 | `claude-notion.py:433` 只管本地可见工具，管不到远端已声明的原生工具 [C] |
| F 整轮丢弃含受限调用的回合 | 被否决 | 会把误调后已自愈的有效回答一起丢掉，反向引出另一类漏放（见 Q12 与 `51eb596` → `c34c1a4` 那一刀） |

## 终版改法要点（[C] 读 HEAD 源码）

- 入口默认关：`internal/proxy/config.go:94-97` 新增 `proxy.cloud_agent_enabled`（默认 false），`internal/proxy/cloud_agent.go:502-524` 惰性建实例，未开启直接 `403 cloud_agent_disabled` 且不创建状态锁文件，挂载点 `cmd/notion-manager/main.go:232`。
- 逐轮拦截去分支化：`internal/proxy/agent_thread.go:2144` 不再被 `isPlainTextReply` 包裹，流式侧同步去掉 `tooled` 门控（`:1968`），续问上限从 1 提到 2（`:2076`、`:2148`）。
- 危险项永不豁免：新增 `isCloudSubagentToolName`（`agent_thread.go:361`，1 个精确名 + 3 条 substring），使「报错后已自愈」的豁免（`:398`）对云端子 Agent 失效。
- 客户端面：启动器侧工具白名单 `claude-notion.py:433`，核心工具名不许被环境变量关掉（`:414-421` 直接抛错）。
- 同口径外溢到新渠道：`dae0679`（PR #408 / Issue #403，2026-10-25，6 files +139/−31 [B]）。

## 三档判定

- **初级（答到即合格）**：能说「提示词禁用不够，要在网关侧拦」，并指出「模型说已生成文件但本机没有」说明执行发生在远端。
  典型不足：只停在「加个过滤」，说不清拦在哪一步、拦完怎么处理。
- **中级（答到良好）**：能拆出三层——入口默认关、逐轮检测重答、客户端裁剪工具面；能指出「拦截判定被分支条件跳过」这一类结构性漏点，并说明为什么混排轮最容易漏。
  加分：知道续问要有次数上限，且失败必须显式回错而不是静默空回复。
- **高级（答到优秀）**：能把「豁免」讲成名单治理——危险度不同的能力不能共用一条 `errored && recovered → 放行`；能主动指出提示词层禁令有字节预算上限（645 B 断言），因此提示词只能当地基不能当主力；能指出「默认关闭只保护未配置状态」这一残余风险。
  最佳表现：主动谈可观测性——拦截时必须留下只含工具名与 seq 的埋点，正文不进日志。

## 追问答案

**1. 剩余失效条件**

- 上游给云端子 Agent 换名或新增同类工具 → `isCloudSubagentToolName` 的 4 条规则不覆盖，重新被自愈豁免放行（[C] 代码事实）。
- 正文翻案走的是词表外的新措辞 → 纯文本兜底正则（`agent_thread.go:525`）不命中（[C]）。
- 续问被上游拒（HTTP 400）时整轮只能判失败，不能静默重放。
- 最快发现办法：拦截埋点命中率 + 「含受限调用却成功交付」的反向埋点，二者背离即告警；而不是等用户报「文件打不开」。

**2. 换到 RPC 网关 / 服务网格的 egress 控制**

- 可以省掉的：客户端裁剪层（等价物是 SDK 侧方法白名单，属可选加固）。
- 必须保留的：**启动期默认 deny**（NetworkPolicy / Sidecar 出站白名单）+ **逐请求层判定**（不能只在业务代码里判，因为调用路径分支多）。
- 结构同构点：把「最危险的一类能力」单列永不豁免名单，与「可重试可自愈」的普通失败分开治理；两者混进同一条 `if` 就是本题的反例。
- 变体：换成消息队列即「消费者权限 vs 重试幂等」；换成关系库即「收回 PUBLIC 授权 + 逐语句 DDL 拦截 + 连接串裁剪」。

**3. 误杀 vs 漏放的取舍**

- 安全边界类（远端执行了不该执行的命令、把本机数据交给远端容器）→ 宁可多拦；误杀代价是延迟与一轮重问，漏放代价不可回滚。
- 体验边界类（模型误调后已产出有效回答）→ 用「同轮自愈」豁免放行，但豁免必须带能力黑名单兜底。
- 判定顺序：先过永不豁免名单，再判自愈，最后判文本措辞兜底。
- 回归必须成对（正向拦得住 + 反向不误杀），否则任一方向的补丁都会把另一方向打回红色。

## 实跑凭据（[D] 当轮 exit 0）

- `go test ./internal/proxy/ -run 'TestIssue289CloudSubagentAndBlockedToolsAllBranches|TestAgentBlockedNotionWorkspaceToolOrSandboxInterceptedInPlace|TestAgentThreadSubagentRoutingProtocol' -count=1 -v` → `ok 1.279s`，4 subtest 全 PASS。
- `go test ./cmd/notion-manager/ -run 'TestNewMux_CloudAgentDisabledByDefaultAndConfigurable' -count=1` → `ok 0.489s`。
- `python3 -m unittest test_claude_notion.SubagentLauncher test_claude_notion.DefaultAndExtraTools -v` → `Ran 23 tests / OK`。

## 扣分点

- 认为「把例外删掉」就等于封禁，答不出运行期检测为什么还得留着。
- 把拦截写成「检测到就报错给用户」，丢失了「原地续问重答」这条主路径。
- 说不清为什么续问要有上限，或主张无限重试直到模型听话。
- 主张删掉上游工具声明（不可行）或删掉整个云端能力（被否决：保留接口，改为默认关）。
- 只用文字约定，给不出任何可执行断言。
- 数字口径漂移：把仓内文档记录的 27k / 25 条当实测值引用（应标 [E]）。

## 可迁移性

- 一句话：任何「宿主自带工具 + 代理注入协议」的系统都同构——把默认 deny 放在传输层与配置层，把逐请求检测 + 原地纠正放在交付前那一刻，把「能力危险度名单」与「自愈豁免」分开维护。
- 变体举例：MCP 网关工具白名单、IDE Assistant 转远端推理、Copilot BYO-model、消息队列消费者权限、RPC 网关 egress 白名单。
