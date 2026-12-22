# Tool catalog JSON

提交到仓库的目录格式，与 NENE2 的 `docs/mcp/tools.json` 兼容。

## Top-level shape

```json
{
  "tools": [
    {
      "name": "getHealthCheck",
      "title": "Health check",
      "description": "GET /health/index",
      "safety": "read",
      "source": {
        "type": "openapi",
        "operationId": "healthCheck",
        "method": "GET",
        "path": "/health/index"
      },
      "inputSchema": {
        "type": "object",
        "properties": {},
        "additionalProperties": false
      },
      "responseSchemaRef": null
    }
  ]
}
```

## Rules

| Field | Rule |
| --- | --- |
| `name` | 在整个目录中唯一（v0.1.3+ 起强制） |
| `safety` | 只能是 `read` 或 `write`（在目录加载时强制检查；非 read 在发送 HTTP 前需要 env 中的 Bearer） |
| `source.type` | 在 JSON 目录中必须为 `openapi` |
| `source.path` | 推荐使用相对路径；会追加到基础 URL 之后 |
| `inputSchema` | 供 MCP 客户端使用的 JSON Schema 对象 |

## Path parameters

在 `path` 中使用 `{param}`；在 `tools/call` 参数中提供值。

**NeNe：** 路径如 `/todo/item/id_{id}` — 按 OpenAPI 路径原样复制，不要写成 `/todo/item/{id}`。见 [NeNe 目录模式](/zh/howto/neene-catalog-patterns)。

## 查询参数（GET）

**GET** 工具中未用于 `{path}` 的参数会变为 **查询字符串**。见 [工具目录 JSON（英文版）](/reference/catalog-format)。

## Validation errors

无效的 JSON、重复的名称或缺少必填字段会使 `tools/list` 失败，并返回安全的 JSON-RPC 错误。

## Sample

完整示例：[NeNe health 目录示例](/zh/howto/health-catalog-example)。
