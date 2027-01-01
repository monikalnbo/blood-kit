# blood-kit

[English](README.md) | 简体中文

Blood 通用基础库：数学、字符串、数据结构、JSON、CSV、时间、随机、日志、加密校验、Schema 校验、测试、评测、追踪，一个包按模块导出。

这是核心包。AI agent 写 Blood 代码时需要一个常用函数，大概率就在这里。

Blood 是一门 AI agent 写代码用的语言，绝大部分 Blood 代码由 AI 生成、基本无人审核。本包为此而设计：命名可预测、签名简单、错误结构化可机读、示例可直接复制、行为确定、无隐藏全局状态、内联测试即规格（`blood test` 验证每个模块）。故意做成一个大包——agent 不在乎包多大，只在乎需要的功能能不能用。

**最低 Blood 版本：0.0.21。** 在 Blood 0.0.21、0.0.22、0.0.23、0.0.24、0.0.25、0.0.26、0.0.27、0.0.28 与 0.0.29（pre-alpha，CI 矩阵：最新版+上一版）上实测。除 `std` 外零依赖。

## Blood 版本对照表

像 Minecraft 的 mod 一样，每个 Blood 版本对应一个适配包版本。
按你的 Blood 工具链版本选对应的包：

| Blood 版本 | 包版本 | 状态 |
|---|---|---|
| 0.0.21 | [v0.1.0-blood0.0.21](https://github.com/monikalnbo/blood-kit/releases/tag/v0.1.0-blood0.0.21) | ✅ 已实测（[CI](https://github.com/monikalnbo/blood-kit/actions)） |
| 0.0.22 | [v0.1.0-blood0.0.22](https://github.com/monikalnbo/blood-kit/releases/tag/v0.1.0-blood0.0.22) | ✅ 已实测（[CI](https://github.com/monikalnbo/blood-kit/actions)） |
| 0.0.23 | [v0.1.0-blood0.0.23](https://github.com/monikalnbo/blood-kit/releases/tag/v0.1.0-blood0.0.23) | ✅ 已实测 ([CI](https://github.com/monikalnbo/blood-kit/actions)) |
| 0.0.24 | [v0.1.0-blood0.0.24](https://github.com/monikalnbo/blood-kit/releases/tag/v0.1.0-blood0.0.24) | ✅ 已实测 ([CI](https://github.com/monikalnbo/blood-kit/actions)) |
| 0.0.25 | [v0.1.0-blood0.0.25](https://github.com/monikalnbo/blood-kit/releases/tag/v0.1.0-blood0.0.25) | ✅ 已实测 ([CI](https://github.com/monikalnbo/blood-kit/actions)) |
| 0.0.26 | [v0.1.0-blood0.0.26](https://github.com/monikalnbo/blood-kit/releases/tag/v0.1.0-blood0.0.26) | ✅ 已实测 ([CI](https://github.com/monikalnbo/blood-kit/actions)) |
| 0.0.27 | [v0.1.0-blood0.0.27](https://github.com/monikalnbo/blood-kit/releases/tag/v0.1.0-blood0.0.27) | ✅ 已实测 ([CI](https://github.com/monikalnbo/blood-kit/actions)) |
| 0.0.28 | [v0.1.0-blood0.0.28](https://github.com/monikalnbo/blood-kit/releases/tag/v0.1.0-blood0.0.28) | ✅ 已实测 ([CI](https://github.com/monikalnbo/blood-kit/actions)) |
| 0.0.29 | [v0.1.0-blood0.0.29](https://github.com/monikalnbo/blood-kit/releases/tag/v0.1.0-blood0.0.29) | ✅ 已实测 ([CI](https://github.com/monikalnbo/blood-kit/actions)) |

## 快速验证与宿主边界

| 项目 | 说明 |
|---|---|
| **核心入口（Entry point）** | [`json.blood`](https://github.com/monikalnbo/blood-kit/blob/main/json.blood)（其余模块：[`collections.blood`](https://github.com/monikalnbo/blood-kit/blob/main/collections.blood)、[`crypto.blood`](https://github.com/monikalnbo/blood-kit/blob/main/crypto.blood)、[`schema.blood`](https://github.com/monikalnbo/blood-kit/blob/main/schema.blood)、[`eval.blood`](https://github.com/monikalnbo/blood-kit/blob/main/eval.blood)、[`time.blood`](https://github.com/monikalnbo/blood-kit/blob/main/time.blood)、[`trace.blood`](https://github.com/monikalnbo/blood-kit/blob/main/trace.blood)） |
| **已测编译器版本** | Blood `0.0.21`、`0.0.22`、`0.0.23`、`0.0.24`、`0.0.25`、`0.0.26`、`0.0.27`、`0.0.28`、`0.0.29`（CI 矩阵 + 每日 `latest` canary） |
| **一条命令验证** | `blood check && blood test` |
| **负例测试（Negative fixtures）** | 内置测试覆盖非法 JSON / `MAX_DEPTH` 嵌套超限（`json.blood`）、无效并查集 ID（`collections.blood`）、畸形时间戳（`time.blood`）、缺失/失败评估用例（`eval.blood`） |

**Blood 与宿主边界：** `blood-kit` 为纯确定性库，负责解析、边界检查、校验与数据结构；宿主环境需自行提供时钟/随机熵/持久化能力，且**不要**将 `blood_kit.crypto` 用于生产安全场景（未经审计、非常量时间实现）。


## 安装

```sh
blood pkg add github:monikalnbo/blood-kit@v0.1.0
# 或用 blood-pip 本地 vendored 安装：
blood-pip install blood_kit --target my-app
```

## 模块

| 模块 | 文件 | API 规模 |
|---|---|---|
| `blood_kit.math` | `math.blood` | 46 个公开项 |
| `blood_kit.string` | `string.blood` | 15 个公开项 |
| `blood_kit.collections` | `collections.blood` | 43 个公开项 |
| `blood_kit.json` | `json.blood` | 28 个公开项 |
| `blood_kit.csv` | `csv.blood` | 2 个公开项 |
| `blood_kit.time` | `time.blood` | 40 个公开项 |
| `blood_kit.random` | `random.blood` | 15 个公开项 |
| `blood_kit.log` | `log.blood` | 17 个公开项 |
| `blood_kit.crypto` | `crypto.blood` | 11 个公开项 |
| `blood_kit.schema` | `schema.blood` | 36 个公开项 |
| `blood_kit.test` | `test.blood` | 18 个公开项 |
| `blood_kit.eval` | `eval.blood` | 28 个公开项 |
| `blood_kit.trace` | `trace.blood` | 20 个公开项 |

用限定名调用，如 `blood_kit.<模块>.函数(...)`。Blood 没有 import。

## 示例

```blood
let v = blood_kit.math.Vec2.new(3.0, 4.0)
let len = blood_kit.math.Vec2.length(v)          // 5.0
let parsed = blood_kit.json.parse("{\"name\": \"lnbo\", \"n\": 42}")?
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
