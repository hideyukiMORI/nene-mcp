# ツールカタログ JSON

リポジトリにコミットして使う、NENE2 の `docs/mcp/tools.json` と互換性のあるカタログ形式です。

## トップレベルの構造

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

## ルール

| フィールド | ルール |
| --- | --- |
| `name` | カタログ内で一意（v0.1.3 以降で強制） |
| `safety` | **`read` または `write` のみ**（カタログの読み込み時に強制。`write` は、env に Bearer トークンがなければ **HTTP リクエストの送信前に**拒否） |
| `source.type` | JSON カタログでは必ず `openapi` を指定する |
| `source.path` | ベース URL に連結されるパス（相対指定を推奨） |
| `source.operationId` | 追跡できるように、OpenAPI の `operationId` と一致させる |
| `inputSchema` | MCP クライアント向けの JSON Schema オブジェクト |

## パスパラメータ

`path` に `{param}` を書き、値は `tools/call` の引数で渡します。nene-mcp は置き換える値をそれぞれ URL エンコードします。

**NeNe の規約:** `/todo/item/id_{id}` のようなパスは、OpenAPI の記載どおりに書いてください。`/todo/item/{id}` に変更しないでください。[NeNe カタログパターン](/ja/howto/neene-catalog-patterns) を参照してください。

## クエリパラメータ（GET）

`GET` ツールでは、`{param}` のトークンとして**使われなかった**引数が **クエリ文字列** として追加されます（`http_build_query`）。

カタログエントリの例:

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

`{ "sku": "WIDGET-1" }` を付けた `tools/call` → `GET /api/inventory/items?sku=WIDGET-1`。

POST、PUT、PATCH のツールでは、残りの引数が JSON ボディになります（クエリ文字列にはなりません）。

## safety と HTTP メソッド

`safety` が制御するのは **nene-mcp の fail-closed チェック**です。OpenAPI の security とは別のものです。

| `source.method` | OpenAPI の認証 | 推奨する `safety` |
| --- | --- | --- |
| GET | 公開 | `read` |
| GET | Bearer 必須 | `read` + MCP の env に `NENE_MCP_BEARER_TOKEN` を設定 |
| POST / PUT / PATCH / DELETE | Bearer 必須 | **`write`**（env に Bearer がなければ fail-closed） |

fail-closed になることを期待して、Bearer で保護された **POST** に `"safety": "read"` を指定**しないでください**。Bearer トークンが設定されていなければ、nene-mcp はトークンなしでリクエストを送信し、API は 401 を返します。[書き込みツールと Bearer — safety ラベルと HTTP メソッド](/ja/howto/write-tools-bearer#safety-label-vs-http-method) を参照してください。

## 検証エラー

JSON が不正な場合、名前が重複している場合、必須フィールドが欠けている場合は、`tools/list` が安全な JSON-RPC エラーで失敗します。

## サンプル

NeNe health の完全な例: [NeNe health カタログ例](/ja/howto/health-catalog-example)
