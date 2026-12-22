# NeNe health カタログ例

次の JSON を NeNe アプリの `docs/mcp/tools.json` にコピーします。NeNe の OpenAPI 定義（`operationId: healthCheck`）に対応しています。

詳細: [英語版](/howto/health-catalog-example)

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

`NENE_MCP_TOOLS_JSON` には **絶対パス** を指定してください。
