# Environment variables

| 变量 | 是否必需 | 说明 |
| --- | --- | --- |
| `NENE_MCP_API_BASE_URL` | 是 | REST 基础 URL（例如 `http://localhost:8080`） |
| `NENE_MCP_TOOLS_JSON` | 否 | 工具目录 JSON 的绝对路径 |
| `NENE_MCP_BEARER_TOKEN` | 使用写入工具时必需 | 用于受保护端点的 Bearer 令牌 |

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

## Example (Cursor)

```json
"env": {
  "NENE_MCP_API_BASE_URL": "http://localhost:8080",
  "NENE_MCP_TOOLS_JSON": "/ABS/PATH/docs/mcp/tools.json"
}
```
