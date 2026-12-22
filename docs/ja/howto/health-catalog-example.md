# NeNe health カタログ例

次の JSON を NeNe アプリの `docs/mcp/tools.json` にコピーします。NeNe の `docs/api/openapi.yaml`（`operationId: healthCheck`）に対応しています。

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

## サブディレクトリへのデプロイ（`URI_ROOT`）

NeNe をパスの prefix 配下で動かす場合は、その prefix を含めて **`NENE_MCP_API_BASE_URL`** を設定します（例: `http://localhost:8080/mybiz`）。カタログの path はルート相対（`/health/index`）のままにします。詳細: [NeNe カタログパターン](/ja/howto/neene-catalog-patterns)。

## 確認

```bash
export NENE_MCP_API_BASE_URL=http://localhost:8080
export NENE_MCP_TOOLS_JSON=/ABS/PATH/docs/mcp/tools.json
printf '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"getHealthCheck","arguments":{}}}\n' \
  | php vendor/bin/nene-mcp
```

構造化コンテンツの `statusCode` が 200 であることを確認します。

## 関連

- [ツールカタログ JSON リファレンス](/ja/reference/catalog-format)
- [NeNe 連携](/ja/howto/integrate-nene)
