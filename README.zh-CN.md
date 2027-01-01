# blood-net

[English](README.md) | 简体中文

Blood 网络与协议层：HTTP 服务端/客户端、MCP 协议编解码、OpenAI 兼容 LLM 协议层，一个包按模块导出。

协议层纯计算、可离线测试；测试不使用也不需要任何真实 API key。

Blood 是一门 AI agent 写代码用的语言，绝大部分 Blood 代码由 AI 生成、基本无人审核。本包为此而设计：命名可预测、签名简单、错误结构化可机读、示例可直接复制、行为确定、无隐藏全局状态、内联测试即规格（`blood test` 验证每个模块）。故意做成一个大包——agent 不在乎包多大，只在乎需要的功能能不能用。

**最低 Blood 版本：0.0.21。** 在 Blood 0.0.21、0.0.22、0.0.23、0.0.24、0.0.25、0.0.26、0.0.27、0.0.28 与 0.0.29（pre-alpha，CI 矩阵：最新版+上一版）上实测。除 `std` 外零依赖。

## Blood 版本对照表

像 Minecraft 的 mod 一样，每个 Blood 版本对应一个适配包版本。
按你的 Blood 工具链版本选对应的包：

| Blood 版本 | 包版本 | 状态 |
|---|---|---|
| 0.0.21 | [v0.1.0-blood0.0.21](https://github.com/monikalnbo/blood-net/releases/tag/v0.1.0-blood0.0.21) | ✅ 已实测（[CI](https://github.com/monikalnbo/blood-net/actions)） |
| 0.0.22 | [v0.1.0-blood0.0.22](https://github.com/monikalnbo/blood-net/releases/tag/v0.1.0-blood0.0.22) | ✅ 已实测（[CI](https://github.com/monikalnbo/blood-net/actions)） |
| 0.0.23 | [v0.1.0-blood0.0.23](https://github.com/monikalnbo/blood-net/releases/tag/v0.1.0-blood0.0.23) | ✅ 已实测 ([CI](https://github.com/monikalnbo/blood-net/actions)) |
| 0.0.24 | [v0.1.0-blood0.0.24](https://github.com/monikalnbo/blood-net/releases/tag/v0.1.0-blood0.0.24) | ✅ 已实测 ([CI](https://github.com/monikalnbo/blood-net/actions)) |
| 0.0.25 | [v0.1.0-blood0.0.25](https://github.com/monikalnbo/blood-net/releases/tag/v0.1.0-blood0.0.25) | ✅ 已实测 ([CI](https://github.com/monikalnbo/blood-net/actions)) |
| 0.0.26 | [v0.1.0-blood0.0.26](https://github.com/monikalnbo/blood-net/releases/tag/v0.1.0-blood0.0.26) | ✅ 已实测 ([CI](https://github.com/monikalnbo/blood-net/actions)) |
| 0.0.27 | [v0.1.0-blood0.0.27](https://github.com/monikalnbo/blood-net/releases/tag/v0.1.0-blood0.0.27) | ✅ 已实测 ([CI](https://github.com/monikalnbo/blood-net/actions)) |
| 0.0.28 | [v0.1.0-blood0.0.28](https://github.com/monikalnbo/blood-net/releases/tag/v0.1.0-blood0.0.28) | ✅ 已实测 ([CI](https://github.com/monikalnbo/blood-net/actions)) |
| 0.0.29 | [v0.1.0-blood0.0.29](https://github.com/monikalnbo/blood-net/releases/tag/v0.1.0-blood0.0.29) | ✅ 已实测 ([CI](https://github.com/monikalnbo/blood-net/actions)) |

## 快速验证与宿主边界

| 项目 | 说明 |
|---|---|
| **核心入口（Entry point）** | [`http.blood`](https://github.com/monikalnbo/blood-net/blob/main/http.blood)（其余模块：[`llm.blood`](https://github.com/monikalnbo/blood-net/blob/main/llm.blood)、[`mcp.blood`](https://github.com/monikalnbo/blood-net/blob/main/mcp.blood)） |
| **已测编译器版本** | Blood `0.0.21`、`0.0.22`、`0.0.23`、`0.0.24`、`0.0.25`、`0.0.26`、`0.0.27`、`0.0.28`、`0.0.29`（CI 矩阵 + 每日 `latest` canary） |
| **一条命令验证** | `blood check && blood test` |
| **负例测试（Negative fixtures）** | `http.blood`：`parse rejects garbage`（缺空行/缺冒号请求头）；`llm.blood`：API 错误体解析（`parse_error`）；`mcp.blood`：JSON-RPC 解析失败/非法参数/未知工具错误 |

**Blood 与宿主边界：**
- **Blood 侧负责：** 离线 HTTP/1.1 报文头解析与序列化、OpenAI 兼容请求/SSE 解析、JSON-RPC 2.0 / MCP 消息编解码。
- **宿主侧必须负责：** TLS、`Authorization`/API Key 管理、超时控制、keep-alive/chunked 传输、跨 TCP 分包的完整 `Content-Length` 请求体读取、限流与防重放。注意：`llm.blood` / `mcp.blood` 当前仍为字符串级键值查找，处理不可信嵌套 JSON 前应切到完整解析器（如 `blood_kit.json` 或 `std.json`）。


## 安装

```sh
blood pkg add github:monikalnbo/blood-net@v0.1.0
# 或用 blood-pip 本地 vendored 安装：
blood-pip install blood_net --target my-app
```

## 模块

| 模块 | 文件 | API 规模 |
|---|---|---|
| `blood_net.http` | `http.blood` | 19 个公开项 |
| `blood_net.mcp` | `mcp.blood` | 42 个公开项 |
| `blood_net.llm` | `llm.blood` | 30 个公开项 |

用限定名调用，如 `blood_net.<模块>.函数(...)`。Blood 没有 import。

## 示例

```blood
let req = blood_net.http.build_request("GET", "/health", "localhost", "")
let resp = blood_net.http.parse_response("HTTP/1.1 200 OK\r\nContent-Length: 2\r\n\r\nok")?
```

更多可复制示例在每个模块的内联测试里。

## 测试

```sh
blood test   # 运行每个模块的内联测试
```

CI（`.github/workflows/ci.yml`）在 push 和 PR 时跑同样的测试。

## 贡献

PR 合并前会审查。PR 必须：通过 `blood test`（CI 显示状态）、说明改了什么为什么改、新行为带内联测试。欢迎 AI 协助——在 PR 描述里声明即可。

### 前期启动激励

作为前期启动计划的一部分，面向早期贡献者：**三个 PR = 0.5 USD**。
在五个 Blood 生态包（blood-kit、blood-graphics、blood-net、
blood-agent、blood-pip）累计提交满 3 个 PR，只有通过 CI 且被合并
的才计入，凑数/刷量 PR 不计。奖励在项目一周年时由维护者 lnbo
统一发放。达标后发邮件到 3874471438@qq.com 领取、私下确认发放
渠道——请不要在 PR 或 issue 里公开支付信息。

## 限制与兼容性

- Blood 是 pre-alpha（已测 0.0.21 / 0.0.22 / 0.0.23 / 0.0.24 / 0.0.25 / 0.0.26 / 0.0.27 / 0.0.28 / 0.0.29）：1.0 前不保证兼容，每个 Blood 版本可能需要调整。只用核心语言 + `std` 服务，保证可移植。
- Blood 官方已有 `pkg/*` 包和丰富的 `std`。本包是轻量、可读、agent 友好的替代集，不是官方包的替代品，README 里也如实写明。
- 各模块的具体限制写在对应 `.blood` 文件顶部。

## 许可证

APACHENC-1.0（Apache License 2.0 + NO CLAUDE 排除条款）——**source-available（源码可见）**，不是 OSI 开源。见 [LICENSE](LICENSE)。
