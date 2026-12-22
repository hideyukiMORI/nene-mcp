# MCP 协议支持范围

nene-mcp 通过 stdio 上以换行符分隔的 JSON-RPC，实现了 MCP 的一个**子集**。

## 支持的方法

| 方法 | 说明 |
| --- | --- |
| `initialize` | 返回服务器信息和能力 |
| `tools/list` | 列出内置工具和目录中的工具 |
| `tools/call` | 执行工具（内置工具或基于 HTTP 的工具） |
| `notifications/initialized` | 接受该通知，但不发送响应 |

不支持的方法会返回 JSON-RPC 错误 `-32601`。

## 内置工具

| 名称 | Safety | 说明 |
| --- | --- | --- |
| `nene_mcp_about` | read | 包版本、PHP 版本、解析后的路径（不含密钥） |

## 工具列表的结构

每个工具包含：

- `name`, `title`, `description`
- `inputSchema` (JSON Schema)
- `annotations.readOnlyHint` — 当 `safety: read` 时为 `true`

## tools/call 的结果

基于 HTTP 的工具返回结构化内容：

```json
{
  "statusCode": 200,
  "requestId": "...",
  "body": { }
}
```

发生 HTTP 错误时，会设置 `isError: true`，但仍返回结构化内容。

## 传输与连接失败

当 TCP/HTTP 层无法完成请求（连接被拒绝、DNS 解析失败、超时）时，`tools/call` 会返回带有简短消息的 JSON-RPC **错误**（通常为 `-32603`），而不是包含 `statusCode` 的 `result` 对象。这与可访问的主机返回 HTTP 4xx/5xx 响应的情况不同，后者仍会返回带有 `isError: true` 的结构化内容。

启用写入工具之前，请通过[目录冒烟测试](/zh/howto/catalog-smoke-test)验证 `NENE_MCP_API_BASE_URL`。

## 协议版本

`initialize` 返回 `protocolVersion: 2024-11-05`。
