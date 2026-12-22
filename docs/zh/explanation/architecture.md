# Architecture

```text
┌─────────────────┐     stdio JSON-RPC      ┌──────────────────┐
│  MCP client     │ ◄──────────────────────► │  bin/nene-mcp    │
│  (Cursor, etc.) │                         │  (PHP process)   │
└─────────────────┘                         └────────┬─────────┘
                                                     │ HTTP
                                                     ▼
                                            ┌──────────────────┐
                                            │  Your app        │
                                            │  (NeNe / other)  │
                                            └──────────────────┘
```

## Components

| 组件 | 职责 |
| --- | --- |
| `StdioMcpServer` | JSON-RPC 循环：initialize、tools/list、tools/call |
| `MergedCatalog` | 内置工具 + 可选的 JSON 目录 |
| `JsonToolCatalog` | 加载并校验 `tools.json` |
| `NativeMcpHttpClient` | 向基础 URL 发送 HTTP 请求；从 env 读取 Bearer 令牌；不跟随重定向 |

## Tool execution flow

1. MCP 主机发送 `tools/call`，其中包含工具名称和参数
2. 服务器在目录中查找对应的工具
3. 对于**写入**工具，服务器会检查 `hasAuthentication()`；如果没有 Bearer 令牌，则调用失败
4. 服务器从目录的 `source` 获取 HTTP 方法和路径，填入路径参数，然后发送请求
5. 服务器将响应包装为 MCP 结构化内容（`statusCode`、`body` 等）

## Configuration

所有运行时配置均来自**环境变量** — 包中没有配置文件。

参见[环境变量](/reference/environment-variables)。
