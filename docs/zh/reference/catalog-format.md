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

| 字段 | 规则 |
| --- | --- |
| `name` | 在整个目录中唯一（自 v0.1.3 起强制执行） |
| `safety` | **只能是 `read` 或 `write`**（在目录加载时强制检查；`write` 要求**在发送任何 HTTP 请求之前**，env 中已设置 Bearer 令牌） |
| `source.type` | 在 JSON 目录中必须为 `openapi` |
| `source.path` | 推荐使用相对路径；会追加到基础 URL 之后 |
| `source.operationId` | 应与 OpenAPI 的 `operationId` 一致，以便追溯 |
| `inputSchema` | 供 MCP 客户端使用的 JSON Schema 对象 |

## Path parameters

在 `path` 中使用 `{param}`；在 `tools/call` 参数中提供值。nene-mcp 会对每个替换值进行 URL 编码。

**NeNe 约定：** 对于 `/todo/item/id_{id}` 这类路径，请原样复制 OpenAPI 中的路径，不要改成 `/todo/item/{id}`。见 [NeNe 目录模式](/zh/howto/neene-catalog-patterns)。

## 查询参数（GET）

对于 `GET` 工具，**未用于** `{path}` 占位符的参数会作为**查询字符串**追加到 URL 之后（`http_build_query`）。

目录条目示例：

```json
{
  "name": "searchInventory",
  "safety": "read",
  "source": {
    "type": "openapi",
    "operationId": "searchItems",
    "method": "GET",
    "path": "/api/inventory/items"
  },
  "inputSchema": {
    "type": "object",
    "properties": { "sku": { "type": "string" } },
    "additionalProperties": false
  }
}
```

以 `{ "sku": "WIDGET-1" }` 执行 `tools/call` → `GET /api/inventory/items?sku=WIDGET-1`。

对于 POST、PUT 和 PATCH 工具，其余参数会成为 JSON 请求正文（而不是查询字符串）。

## Safety 与 HTTP 方法

`safety` 控制的是 **nene-mcp 的 fail-closed 检查**，与 OpenAPI 的安全声明相互独立。

| `source.method` | OpenAPI 认证 | 推荐的 `safety` |
| --- | --- | --- |
| GET | 公开 | `read` |
| GET | 需要 Bearer | `read` + 在 MCP env 中设置 `NENE_MCP_BEARER_TOKEN` |
| POST / PUT / PATCH / DELETE | 需要 Bearer | **`write`**（env 中没有 Bearer 时 fail-closed） |

**不要**将受 Bearer 保护的 **POST** 标为 `"safety": "read"` 并期望它会 fail-closed — 如果未设置令牌，nene-mcp 会发送不带 Bearer 令牌的请求，API 将返回 401。见[写入工具与 Bearer — safety 标签与 HTTP 方法](/zh/howto/write-tools-bearer#safety-标签与-http-方法)。

## Validation errors

无效的 JSON、重复的名称或缺少必填字段会使 `tools/list` 失败，并返回安全的 JSON-RPC 错误。

## Sample

NeNe health 的完整示例：[NeNe health 目录示例](/zh/howto/health-catalog-example)。
