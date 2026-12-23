# 其他平台

只要提供与 NENE2 兼容的目录，同一个 stdio MCP 桥接器就能用于**任何 HTTP API**。

## PHP 框架

| 技术栈 | 方案 |
| --- | --- |
| Laravel / Symfony / CodeIgniter | `composer require hideyukimori/nene-mcp`；将基础 URL 指向你的应用 |
| 原生 PHP | 从桥接仓库或应用自身运行 `vendor/bin/nene-mcp` |

## 其他语言

将 nene-mcp 作为 **sidecar PHP 进程**，与 Node、Python 或 Go API 一同运行：

1. API 公开带有 OpenAPI 文档的 REST 端点
2. 根据 OpenAPI 生成或手写 `tools.json`
3. MCP 主机启动 `php /path/to/vendor/bin/nene-mcp`

## 模式 B——原生 PHP 桥接仓库

Field Trial 7 在不使用框架的环境中验证了这一模式：

```text
my-api-bridge/
├── composer.json          # requires hideyukimori/nene-mcp
├── docs/mcp/tools.json
└── .cursor/mcp.json       # spawns vendor/bin/nene-mcp
```

你的 API 可以使用任何语言；只有 MCP 进程需要 PHP 8.2+。

## 非目标

- nene-mcp 不内置 Laravel/Symfony 适配器
- nene-mcp 不会从 OpenAPI 自动生成目录（请使用 NENE2/NeNe 的工具，或手动维护 JSON）

## 相关内容

- [集成 NeNe](/howto/integrate-nene)
- [原生 Bearer 桥接示例](/howto/bearer-native-bridge-example)
- [工具目录格式](/reference/catalog-format)
