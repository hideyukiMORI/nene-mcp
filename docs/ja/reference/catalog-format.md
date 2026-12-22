# ツールカタログ JSON

NENE2 の `docs/mcp/tools.json` と互換性のあるカタログ形式です。

## ルール

| フィールド | ルール |
| --- | --- |
| `name` | カタログ内で一意（v0.1.3+） |
| `safety` | `read` または `write` のみ（書き込みツールは、env に Bearer トークンがなければ HTTP 送信前に拒否） |
| `source.type` | JSON カタログでは必ず `openapi` を指定する |
| `source.path` | ベース URL に連結されるパス（相対指定を推奨） |

## パスパラメータ

`path` 内の `{param}` を `tools/call` の引数の値（URL エンコード済み）に置き換えます。**NeNe** の `/todo/item/id_{id}` のようなパスは、OpenAPI の記載どおりに書いてください。[NeNe カタログパターン](/ja/howto/neene-catalog-patterns) を参照してください。

## クエリパラメータ（GET）

GET ツールでは path に使わなかった引数が **クエリ文字列** になります（例: `sku` → `?sku=WIDGET-1`）。POST、PUT、PATCH のツールでは、残りの引数が JSON ボディになります。

## サンプル

[NeNe health カタログ例](/ja/howto/health-catalog-example)
