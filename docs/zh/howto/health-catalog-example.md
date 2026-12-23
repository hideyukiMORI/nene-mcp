# NeNe health 目录示例

将以下内容复制到 NeNe 应用的 `docs/mcp/tools.json`。该示例与 NeNe 的 `docs/api/openapi.yaml`（`operationId: healthCheck`）一致。

```json
{
  "tools": [
    {
      "name": "getHealthCheck",
      "title": "Health Check",
      "description": "GET /health/index (operationId healthCheck).",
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

## 子目录部署（`URI_ROOT`）

当 NeNe 部署在某个路径前缀下时，请在 **`NENE_MCP_API_BASE_URL`** 中包含该前缀（如 `http://localhost:8080/mybiz`）。目录中的路径仍只写路由本身（`/health/index`），不含前缀。见 [NeNe 目录模式](/zh/howto/neene-catalog-patterns)。

## 验证

```bash
export NENE_MCP_API_BASE_URL=http://localhost:8080
export NENE_MCP_TOOLS_JSON=/绝对路径/docs/mcp/tools.json
printf '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"getHealthCheck","arguments":{}}}\n' \
  | php vendor/bin/nene-mcp
```

预期结构化内容中的 `statusCode` 为 200。

## 相关内容

- [工具目录 JSON](/zh/reference/catalog-format)
- [集成 NeNe](/zh/howto/integrate-nene)
