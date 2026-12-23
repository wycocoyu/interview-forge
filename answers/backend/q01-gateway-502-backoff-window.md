# A01 · 网关 502 只在滚动重启的十几秒里出现，客户端重试 5 次全灭

对应题目：`questions/backend/q01-gateway-502-backoff-window.md`
取材：`clusters/gateway-502-retry.md`，真实语料 Issue #663 / PR #664 / PR #665（前史 #123 / PR #124、#126）

**取数口径标注**（沿用簇笔记统一图例）。全文代码行号一律以素材仓 HEAD `678e919` 为准；文档给的字节数仅原文引用，未自行按转义解码重算：

- [A] `git log` 取提交链与日期
- [B] `git show --stat` / `--shortstat` / `-S` 取改动范围与引入提交
- [C] 读源文件（grep / sed 定位 `file:line`，`wc` 计数）
- [D] 本会话实跑测试命令并核对 exit 0
- [E] 仅仓内文档 / 证据件记录，本会话未复测

---

## 真实根因（三层同时错，缺一不会红字）

1. **恢复时间与退避窗口错配（决定性）**
   容器被 SIGKILL（`exitStatus 137`）后，新容器拉起 + 建连初始化约 **41 秒** [E]；而客户端二进制写死 **5 次快速重试、总窗口约 15 秒** [E]。窗口 < 恢复时间，重试次数再多也只是在空窗里排队。
   最硬的一条证据不是估算，而是埋点上线后抓到的真实记录：`POST /v1/responses` 返回 502 时 `upstream_response_time = 47.923s` [E]。**真实 502 不是瞬间拒绝，是挂了将近 48 秒才回失败**，任何低于 48 秒的退避必然穿透。

2. **停机方式错**
   Compose 侧缺 `stop_grace_period`，10 秒默认等待期一到就被 dockerd 强杀，把「排空」变成「断流」，凭空造出 upstream 空窗 [E]。

3. **观测缺失，导致参数只能拍**
   前置 Nginx 只把 502 写进文本错误日志，Promtail/Loki 无法按字段过滤与告警 [E]。没有结构化 5xx，就没人能量出 47.923s，也就无法回答「退避该设多长」。

第 2 层为什么不是第 1 名：停机方式属于运维可收敛项，但**恢复时间永远存在长尾**（冷镜像、迁移），所以真正能收口的是「窗口对齐实测恢复时间」这条判据。

---

## 填好的取舍表

| 方案 | 代价 | 为什么选 / 不选 |
| :--- | :--- | :--- |
| A. 客户端退避整体拉长 | 用户可感失败时间推到分钟级；故障期排队放大 | **选，但只在对齐 47.9s 之后**。终版 `claude-notion.py:2327-2328` 把 6→12 / 8→15 [C]，`:2331`/`:2338` 加环境变量覆盖，两个写入点（`:2356` 渲染、`:2465` 补历史缺省）都改走函数 [C]。窗口 15s→>60s，恰好跨过实测 47.923s |
| B. 容器优雅停机 | 部署时长变长，需等排空 | **选**。消除 SIGKILL 造成的空窗，是「少造故障」而不是「多兜故障」 |
| C. 先建 5xx 结构化埋点 | 一次性配置改动；需防正常流量开销 | **必选，且应最先做**。`log_format ... escape=json` + `map $status $notion_cloud_is_5xx`，**仅 5xx** 落独立日志文件 → Promtail `gateway-errors` job → Loki [E]。正常 200 流量零额外 I/O 负担 [E]，这是能只采失败流而不牺牲吞吐的关键设计 |
| D. 前置层加 upstream 故障转移与 POST 重投 | 引入重复提交风险，且当前无效 | **有条件选，本例存疑**。`proxy_next_upstream_tries 3` 语义是「换下一台 server」，而当时只有 `127.0.0.1:13001` 一台，**单 upstream 下大概率是空操作**（推断，未实测）。且 `non_idempotent` 打开后放大上界 = `12 × 3 × 5 = 180` 次上游提交（乘法上界，未实测），必须有幂等键兜底 |
| E. 改客户端二进制去掉写死上限 | 法律与维护成本，不可持续 | **明确否决**。Codex CLI 是闭源 Mach-O/ELF 原生编译，终版只做「启动器写配置」层面的增强 [E] |
| F. 只在报错点叠判空与文案 | 零收益，掩盖真因 | **否决**。这是典型的在报错点叠补丁 |

真实演进顺序本身就是答案：**先在代理层内部加自愈（10-15，Issue #123 / PR #124）→ 发现客户端照样放弃 → 才回头补观测与停机（11-06）**。首版的隐含前提是「只要 Bridge 重试够多次，客户端就看到成功」，这个前提错了 [A]。

---

## 防线（实际落位，可复跑）

三层各有一条独立可跑断言：

| 层 | 断言 | 口径 |
| :--- | :--- | :--- |
| 客户端配置层 | `test_claude_notion.py::CodexBridgeTest` 断言云端与本地两套 profile 均渲染出 `request_max_retries = 12` / `stream_max_retries = 15`，并回读 live `config.toml`；新增 `test_codex_retries_config_and_env_override` 断言 env 覆盖成 20/25 | [D] `python3 -m unittest test_claude_notion.py` → Ran **138** tests in 8.366s / OK / exit 0 |
| 代理层（退避形状） | `agentBackoffSleep` 位移硬夹在 `0..3`（`agent_recovery.go:105-132`），即单次最长 `8 × base = 8s` [C]；预算 `agentSubmitMaxAttempts = 5`、`agentDeadlineMaxRetries = 1`（`:96`/`:102`）[C] | [B] 由 `0eac81a` 引入，`5 files changed, 328 insertions(+), 17 deletions(-)` |
| 边缘网关层 | 埋点验收用**临时探针**：加 `location = /test-probe-502`，回读 JSON 确认 `status/upstream_addr/request_time` 字段齐全且已入 Loki，验完删 location + 平滑重载；再用生产真实 502 二次回读确认 [E] | [E] 本会话无法连线上，未复测 |

**为什么埋点放边缘层而不是代理层**：代理自己只知道「我这一跳成功」，502 恰恰发生在它上游；而 Nginx 是唯一同时看得见 client 与 upstream 两个时序的位置（`upstream_response_time` 就是它记下来的）[E]。

**观测信息不进正文**：`34247fc` 曾把 `[bridge:auto-retry] recovered after N step(s)` 拼进成功答案，下一轮被客户端原样回灌、被模型复述，10-17 由 `6904af6` / `9825734` 撤回；终态只保留前缀常量与一条严格正则做入站剥离（`agent_recovery.go:18-20`、`:58-61`），重试诊断只在**最终失败**时随错误消息给出（`:391`）[C]。这条是「任何写进上下文的文本都是下一轮的输入」，不是文案洁癖。

---

## 追问链参考答案

### 1. 恢复时间变成 90 秒，哪条先失效

**先失效的是 A（拉长退避）**。60s 窗口对齐的是本次实测 47.923s，不是恢复时间上界；90s 时照样穿透。这条簇笔记里已明确标为失效边界。

不会失效的是 C（埋点）与 B（优雅停机）：埋点让你 30 秒内就能发现「这次是 90 秒」，停机让长尾变短。所以**这道题的重心是可观测性，不是重试参数**。

### 2. 多层重试的乘积

`客户端 12 × nginx next_upstream 3 × 代理层 agentSubmitMaxAttempts 5 = 180` 次上游提交的理论上界（推断，未实测）[C] 各因子来自代码与文档。

真实翻车点不是这个数字，而是「**两侧都不知道对方在重试**」：仓内记录第三方 NewAPI `v1.0.0-rc.44` 在 `relay/helper/stream_scanner.go` 把代理发出的流内 `event: error` 记为 `soft_errors=1` 吞掉，同时丢弃 `x-should-retry: false` [E]，结果客户端只收到 `message_start` + `ping` 就断流，报 `Streaming response ended before any complete data was received` 后**回退非流式再重发一轮**——两层预算直接叠乘。

安全前提只有两个：① 幂等键（本仓是 thread 绑定 + `clientMessageID`）；② 一个跨层不可被吞的「本次是否可重放」信号。

### 3. 换系统后的变体

- **Envoy / RPC 网关**：`retry_policy` 的 `num_retries` 与 `retry_on: 5xx,connect-failure` 是同一件事，但 Envoy 有原生 `x-envoy-*` 重试预算头与 retry budget 上限，可以直接把「乘积」约束住；本仓是 Nginx，只能靠不吞自定义头。
- **消息队列消费端**：退避变成 `max_receive_count` + 死信队列；47.923s 对应成「消费可见性超时」，判据从「窗口 ≥ 恢复时间」变成「可见性超时 ≥ 最慢处理时长，否则消息重复投递」。
- **关系库连接池**：重启空窗对应成主从切换 / 连接池打空，退避对应成 client 端 reconnect backoff + 只读降级，埋点对应成连接错误必须按错误码分类计数，而不是只留一句 `connection refused`。

### 4. 宁可多一次红字，还是多一层复杂度

高级答案应当给出**判据来源**而不是立场。本仓实际选的立场是：宁可让用户在部署窗口里多等一次，也不让网关盲目重投 POST。理由写在 `internal/proxy/upstream_errors.go:32-36` [C]：号池额度真耗尽时**刻意不返回 503**，而返回 `402 billing_error` + `x-should-retry: false`，源码原话 `It is deliberately not a 5xx/overloaded error, which clients retry with backoff`。

也就是说，「多一次失败」的成本是用户重按一下，「多一层重试」的成本是**白烧号池配额与并发槽位**。判据是失败的可否逆性，不是可用性数字。

---

## 三档判定

**初级（答到这里算及格）**

- 认得出这是「上游暂时不可用」而非客户端网络故障；能说出加重试 / 加退避、且退避要指数而不是固定间隔。
- 能说出容器要优雅停机、不要 SIGKILL。
- 缺：给不出窗口该多长的依据。

**中级（答到这里算胜任）**

- 明确指出**退避窗口必须 ≥ 上游恢复时间**，并主动要求先去量恢复时长，而不是先调参数。
- 能说出客户端是闭源二进制，只能改它读的配置；能把改动落在启动器写配置这一层。
- 能识别多层重试会叠乘，并主动问「中间层会不会透传重试相关头」。
- 知道正常流量不能全量详尽日志，只采失败流。

**高级（答到这里算加分）**

- 指出**没有结构化 5xx 就没有资格调参数**，先建 `escape=json` + 按状态码 map 的边缘埋点，并用探针回读闭环验收（写了配置 ≠ 采到了）。
- 主动提出「已提交成功的请求不该被 nginx 重投」，对 `non_idempotent` 保持怀疑；能算出乘积上界并给出幂等键前提。
- 能说出 `proxy_next_upstream_tries` 在单 upstream 语义下不成立，追问「第二台 upstream 在哪」——蓝绿双实例本来就有条件。
- 能区分瞬时与终态错误，并指出**终态错误必须返回不可重试标记**，否则退避拉长会变成自我 DDoS。

---

## 扣分点清单

- 只答「把 5 次改成 12 次」，说不清 12 是怎么算出来的。
- 把 HTML 502 归因为客户端网络问题，不看 `upstream_response_time`。
- 在没有按字段可查的 5xx 数据前就调重试参数。
- 提出改闭源客户端二进制（违反硬约束）。
- 在只有单台 upstream 的前提下宣布「已做故障转移」。
- 把自动重试说明写进返回正文。
- 声称「配置已加，所以已生效」，没有探针回读与生产二次回读。
- 说不出终态错误为什么要返回不可重试标记。

---

## 可迁移性一句话

任何多层重试链路（RPC 网关、消息消费、CDN 回源、K8s 滚动发布）都成立：**先量恢复时长，再定退避窗口；先建按字段可查的失败流埋点，再调任何参数；已提交成功的写操作默认不进重试**。

唯一不可迁移的是手段本身——本仓靠改启动器注入 TOML 来绕开闭源客户端的写死次数，换个客户端未必有这层配置面。

---

## 本答案的数字来源逐条对账

| 数字 | 口径 | 取法 |
| :--- | :--- | :--- |
| 5 次 / ~15s / 41s / exitStatus 137 | [E] | 读 `docs/evidence/issue-663-gateway-502-diagnosis-20261106.md:29-45`，本会话未连线上 |
| `upstream_response_time = 47.923s` | [E] | 同件 `:114-115` 的生产真实 502 JSON；探针那条在 `:88-99`，勿混引 |
| 6→12 / 8→15 | [B][C] | `git show 59ddf13` 看 diff；`grep -n CODEX_DEFAULT claude-notion.py` 得 `:2327-2328` |
| 两个写入点 `:2356` / `:2465` | [C] | `grep -n "request_max_retries = " claude-notion.py` |
| shift 夹 0..3、attempts 5、deadline 重试 1 | [C] | `sed -n '88,133p' internal/proxy/agent_recovery.go` |
| 138 tests / 8.366s / exit 0 | [D] | `python3 -m unittest test_claude_notion.py` |
| go 定向用例 ok 1.003s / exit 0 | [D] | `go test ./internal/proxy -run '三条具名用例' -count=1` |
| 簇 19 提交 / 58 文件 / 23 天 | [A][B] | `git merge-base --is-ancestor` 逐条确认可达；`git show --name-only <19 SHA>` 去重计数；首末提交日期差。集合内 patch-id 互不相同（`git patch-id --stable`），**未做去重**；Issue #250 那组改动经 PR #254（`2fe2549`+`48986a0`）与 PR #260（`2de1810`+`4d2ebee`）**双落 main**，集合只收 PR #260 那一半，且 `48986a0` 与 `4d2ebee` patch-id 完全相同，故 19 是提交数不是独立返工数。日期按 author date 自身时区归日，改按 UTC 或 +0800 归日跨度仍为 23 天 |
| 180 次乘积上界、单 upstream 下 tries=3 无效 | 推断，**未实测** | 由 `12 × 3 × 5` 算出与 nginx 指令语义推出，无仓内用例，正文已标 |
