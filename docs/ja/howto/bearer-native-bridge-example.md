# Bearer ネイティブ bridge 例

API がセッション Cookie ではなく **`Authorization: Bearer`** を使う場合は、env に設定した固定トークンで **認証付きの読み取りと書き込み** を MCP 経由で実行できます。Cookie ベースのホストについては、[NeNe カタログパターン](/ja/howto/neene-catalog-patterns) を参照してください。

この手順は、フィールドトライアル 206（FT206）の構成に対応しています。HTTP API のサイドカーとして動かす、素の PHP のブリッジです（API の言語は問いませんが、MCP プロセスには PHP 8.2+ が必要です）。

## パターン

```text
inventory-api/          # your API (Node, Go, PHP, …) — Bearer auth
bridge/
├── composer.json       # requires hideyukimori/nene-mcp
├── docs/mcp/tools.json
└── .cursor/mcp.json    # spawns vendor/bin/nene-mcp
```

## 1. ブリッジをインストールする

```bash
mkdir inventory-bridge && cd inventory-bridge
composer require hideyukimori/nene-mcp:^0.1
```

サイドカー構成については、[その他プラットフォーム](/ja/howto/other-platforms) を参照してください。

## 2. Bearer トークンを取得する（MCP の外で）

まず、API の通常の client-credentials フローやログインフローを使って、MCP の**外で**トークンを取得します（curl、CI のシークレット、管理画面など）。レスポンスの形の例:

```json
{ "token": "your-agent-token", "token_type": "Bearer" }
```

トークンは MCP ホストの env に置きます。`tools.json` や git には**決して**置かないでください:

```json
"env": {
  "NENE_MCP_API_BASE_URL": "http://127.0.0.1:9090",
  "NENE_MCP_TOOLS_JSON": "/ABS/PATH/docs/mcp/tools.json",
  "NENE_MCP_BEARER_TOKEN": "your-agent-token"
}
```

::: warning `write` を指定したトークン発行ツール
**トークンエンドポイント**を `"safety": "write"` としてカタログに載せた場合も、nene-mcp は HTTP リクエストを送信する前に `NENE_MCP_BEARER_TOKEN` を要求します（fail-closed）。公開されているトークンルートでは、env に**プレースホルダ**の Bearer トークンを設定して fail-closed のチェックを通すか、トークンの取得をカタログに含めないでください。
:::

## 3. カタログ（在庫管理のサンプル）

```json
{
  "tools": [
    {
      "name": "getHealth",
      "title": "Health",
      "description": "Public GET /health",
      "safety": "read",
      "source": {
        "type": "openapi",
        "operationId": "health",
        "method": "GET",
        "path": "/health"
      },
      "inputSchema": {
        "type": "object",
        "properties": {},
        "additionalProperties": false
      },
      "responseSchemaRef": null
    },
    {
      "name": "listInventoryItems",
      "title": "List inventory",
      "description": "Bearer-protected GET /api/inventory/items",
      "safety": "read",
      "source": {
        "type": "openapi",
        "operationId": "listItems",
        "method": "GET",
        "path": "/api/inventory/items"
      },
      "inputSchema": {
        "type": "object",
        "properties": {},
        "additionalProperties": false
      },
      "responseSchemaRef": null
    },
    {
      "name": "createInventoryItem",
      "title": "Create item",
      "description": "Bearer-protected POST /api/inventory/items",
      "safety": "write",
      "source": {
        "type": "openapi",
        "operationId": "createItem",
        "method": "POST",
        "path": "/api/inventory/items"
      },
      "inputSchema": {
        "type": "object",
        "properties": {
          "sku": { "type": "string" },
          "qty": { "type": "integer" }
        },
        "required": ["sku"],
        "additionalProperties": false
      },
      "responseSchemaRef": null
    }
  ]
}
```

## 4. 保護された **読み取り** ツールと Bearer

nene-mcp は `safety: read` のツールを fail-closed の対象に**しません**。ただし、API 側が GET リクエストにも Bearer トークンを要求することがあります。

| 症状 | 対処 |
| --- | --- |
| `listInventoryItems` → HTTP **401**、`isError: true` | MCP の env に `NENE_MCP_BEARER_TOKEN` を設定する（env が設定されていれば、GET でもトークンが送信される） |
| 書き込みツールが HTTP 送信前にブロックされる | 想定どおりの fail-closed — 先に Bearer を設定する |

NeNe のセッション Cookie と違い、env の Bearer トークンは**ステートレス**な MCP 呼び出しをまたいで有効です。

## 5. スモークテスト

```bash
export NENE_MCP_API_BASE_URL=http://127.0.0.1:9090
export NENE_MCP_TOOLS_JSON=/ABS/PATH/docs/mcp/tools.json
export NENE_MCP_BEARER_TOKEN=your-agent-token

printf '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"listInventoryItems","arguments":{}}}\n' \
  | php vendor/bin/nene-mcp
```

HTTP **200** が返り、構造化コンテンツに `items` を含む JSON ボディが入っていることを確認します。

書き込みのスモークテスト:

```bash
printf '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"createInventoryItem","arguments":{"sku":"AGENT-1","qty":1}}}\n' \
  | php vendor/bin/nene-mcp
```

**201**（または API の成功コード）が返ることを確認します。

GET の絞り込み（任意）— 検索ツールの `inputSchema` に `"sku"` を追加します。GET の引数のうち、パスパラメータとして使われないものはクエリ文字列になります（[ツールカタログ JSON](/ja/reference/catalog-format)）。

## 6. チーム向けチェックリスト — 部分カタログを防ぐ

エージェントに「在庫管理ツールが使えます」と伝える前に、次を確認してください:

1. `tools/list` に、期待するツール名が**すべて**表示される（`getHealth` だけではない）。
2. 読み取りツールと書き込みツールの**それぞれ**で、[カタログのスモークテスト](/ja/howto/catalog-smoke-test) を実行する。
3. `.cursor/mcp.json` に設定したパスと同じ場所に `tools.json` をコミットする。
4. Bearer が必要な、データを変更するツールには `read` ではなく `"safety": "write"` を使う（[safety ラベルと HTTP メソッド](/ja/howto/write-tools-bearer#safety-label-vs-http-method)）。

ドキュメントで在庫管理ツールを約束しながら health だけのカタログをデプロイするのは、運用者側のミスです。MCP は欠けているツールを推測できません。

## 関連

- [書き込みツールと Bearer](/ja/howto/write-tools-bearer)
- [NeNe カタログパターン](/ja/howto/neene-catalog-patterns) — Cookie 認証のホスト
- [その他プラットフォーム](/ja/howto/other-platforms)
