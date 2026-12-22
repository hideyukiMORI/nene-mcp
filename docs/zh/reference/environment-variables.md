# Environment variables

| 变量 | 是否必需 | 说明 |
| --- | --- | --- |
| `NENE_MCP_API_BASE_URL` | 是 | REST 基础 URL（例如 `http://localhost:8080`） |
| `NENE_MCP_TOOLS_JSON` | 否 | 工具目录 JSON 的绝对路径 |
| `NENE_MCP_BEARER_TOKEN` | 使用写入工具时必需 | 用于受保护端点的 Bearer 令牌 |

## 中小企业 / staging 运维（可选）

| 变量 | 默认值 | 说明 |
| --- | --- | --- |
| `NENE_MCP_HTTP_TIMEOUT_SEC` | `10` | HTTP 流超时时间，单位为秒（`1`–`120`；无效值会回退为 `10`） |
| `NENE_MCP_TLS_CA_FILE` | 未设置 | 用于 `https://` 基础 URL 的 PEM CA 证书包的绝对路径（内部/staging CA） |
| `NENE_MCP_LOG` | 未设置 | 设为 `stderr` 时，每次 HTTP 调用会在 **stderr** 上记录一行安全日志（方法、路径、状态码、耗时 — 绝不包含 Bearer 令牌或正文） |

见[中小企业采用检查清单](/zh/explanation/smb-adoption-checklist)。

## NENE2 aliases

为保持兼容，也接受以下别名：

| nene-mcp | 别名 |
| --- | --- |
| `NENE_MCP_API_BASE_URL` | `NENE2_LOCAL_API_BASE_URL` |
| `NENE_MCP_TOOLS_JSON` | `NENE2_LOCAL_TOOLS_JSON` |

## Behavior notes

- 省略 `NENE_MCP_TOOLS_JSON` → 只列出 `nene_mcp_about`
- 目录路径无效 → `tools/list` 失败并返回 JSON-RPC 错误
- Bearer 令牌绝不会出现在工具响应或日志中
- `NENE_MCP_LOG=stderr` 绝不会写入 stdout（JSON-RPC 通信保持干净）

## Example (Cursor)

```json
"env": {
  "NENE_MCP_API_BASE_URL": "http://localhost:8080",
  "NENE_MCP_TOOLS_JSON": "/ABS/PATH/docs/mcp/tools.json",
  "NENE_MCP_HTTP_TIMEOUT_SEC": "30",
  "NENE_MCP_LOG": "stderr"
}
```

## 示例（staging HTTPS + 私有 CA）

```json
"env": {
  "NENE_MCP_API_BASE_URL": "https://staging-api.example.internal",
  "NENE_MCP_TOOLS_JSON": "/ABS/PATH/docs/mcp/tools.json",
  "NENE_MCP_BEARER_TOKEN": "from-secret-store",
  "NENE_MCP_TLS_CA_FILE": "/etc/ssl/certs/internal-ca.pem",
  "NENE_MCP_HTTP_TIMEOUT_SEC": "45",
  "NENE_MCP_LOG": "stderr"
}
```
