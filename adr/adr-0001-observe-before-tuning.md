# ADR-0001 · 5xx 埋点先于退避调参

- 状态：已采纳（2026-11-06）
- 来源簇：[gateway-502-retry](../clusters/gateway-502-retry.md)
- 收口：`59ddf13`（Fixes #663 / PR #664）+ `8ec63f1`（PR #665 证据归档），此前 19 次提交
- 关联题：q01 q13 q14 q17

## 先说人话

上游服务重启时会有几十秒完全连不上。客户端那会儿只等 15 秒就放弃，还把原始的 HTML 错误页直接甩给用户看。

第一反应都是「多试几次」。但当时根本没人知道上游到底多久能恢复，试几次纯属猜。

所以这一步先做另一件事：让每次 5xx 都能在日志里查到卡了多久。查到是 47.9 秒之后，才把等待窗口拉到 60 秒以上，并且一次改动同时管四层：日志、停机、网关转发、客户端重试次数。

代价写得很清楚：等得久意味着用户也要多等才能看到失败。

## 背景与约束

上游容器被 SIGKILL 后出现 41 秒空窗，实测一条 502 的 `upstream_response_time` 为 47.923 秒（证据件 :114-115）。

客户端当时的退避窗口只有约 15 秒，5 次快速重试全部落在空窗内，且直抛 HTML 502 给终端。

## 决策

在拿到「按字段可查的 5xx 结构化埋点」之前，任何人没有资格调整重试参数。

拿到之后，退避窗口必须对齐实测恢复时长而不是重试次数，并且观测、停机、网关、客户端四层要同一次改动里一起动。

## 落点

| 层 | 改法 | 位置 |
| :--- | :--- | :--- |
| 观测 | `escape=json` 的 5xx 专用 log_format + `map $status $notion_cloud_is_5xx`，仅 5xx 落独立日志，Promtail 推 Loki | 云端 Nginx / Promtail（仓外） |
| 停机 | `compose.yaml` 给容器加 `stop_grace_period` | 云端 compose（仓外） |
| 网关 | `proxy_next_upstream error timeout http_502 http_503 non_idempotent` + `tries 3` + `timeout 15s` | 云端 Nginx（仓外） |
| 客户端 | `request_max_retries` 6→12、`stream_max_retries` 8→15，支持环境变量覆盖 | `claude-notion.py:2327-2342` |

仓内唯一进代码的是客户端那一层（`59ddf13`，7 files / +47 / −16）：常量提档在 `:2327-2328`，新增 `_codex_request_max_retries()` / `_codex_stream_max_retries()`（`:2331` / `:2338`），只在 `raw.isdigit() and int(raw) > 0` 时覆盖，两个写入点 `:2356` 渲染 provider table、`:2465` 补齐历史遗留 `config.toml` 的缺省键。

## 被否决的替代方案

| 方案 | 代价 | 为什么否决 |
| :--- | :--- | :--- |
| 只在 Bridge 内部自愈（#123 首版） | 0 改动面 | 实测证伪：客户端仍拿到 HTML 502，用户可感失败没消除 |
| 对正常流量开全量详尽日志 | 高吞吐下日志开销 | 只采故障流，正常流量不承担观测成本 |
| 篡改闭源客户端二进制 | 不可维护 | Codex 是原生 Mach-O/ELF，只在启动器写 TOML 的层面增强 |
| 直接加大 `tries` 到 5 | 与 ADR-0002 冲突 | 下游无幂等键时等于放大重复提交 |

## 防线

- 启动器层：`test_codex_retries_config_and_env_override`（`59ddf13` 引入）断言默认渲染 12/15，注入 `CODEX_REQUEST_MAX_RETRIES=20` 后渲染 20/25。当轮实跑 `python3 -m unittest test_claude_notion.py` → Ran 138 tests / OK / exit 0。
- 边缘层确证流程（`8ec63f1` 记录）：先加临时 `location = /test-probe-502` 打探针，回读 JSON 确认 `status/upstream_addr/request_time` 齐全且已入 Loki，验完就地删 location 并平滑重载，再用生产真实 502 二次回读，最后 `./scripts/deploy-remote-safe.sh --blue-green`，Green 过 `/health` 与 `/v1/models` 后无感切割。

## 失效边界

1. 埋点只覆盖边缘 5xx。首包 HTTP 200 已下发后再断流的情况不会进 5xx 日志（Nginx 只能在 Stream ID 上发 `RST_STREAM`），5xx 面板对这类故障永久失明，只能靠 trace 旁路定性。
2. 60 秒窗口对齐的是本次实测 47.923 秒，不是恢复时间上界。冷镜像拉取或慢迁移超 60 秒时同样穿透，且 retries=12 会把用户可感知失败推到分钟级。
3. `proxy_next_upstream_tries 3` 在只有单台 upstream 时语义上是空操作（推断，未线上实测），这条容灾可能只存在于文档。
4. `stop_grace_period` 在仓内是锚点条件注入：`scripts/deploy-remote-safe.sh:564-568` 只有 compose 文本存在 `restart: unless-stopped` 或 `always` 时才追加 120s，两个锚点都没有时无告警 exit 0。且口径已分叉（文档记 30s，脚本注 120s，该注入早在 10-19 的 `ad58dd7` 就存在，PR #664 根本没动这个脚本）。

## 可迁移模式

多层重试链路（RPC 网格、消息消费、CDN 回源）通用的一句：**先量出恢复时长再定退避窗口，且拉长退避的前提是确定性失败已被显式挡在重试之外**。

本仓敢把 12/15 提上去，是同批提交已落好 `x-should-retry: false` 并在号池侧做了软冷却分流。两条防线任一缺失，拉长退避就是把单点故障放大成排队风暴。
