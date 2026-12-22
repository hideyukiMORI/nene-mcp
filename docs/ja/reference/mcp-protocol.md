# MCP プロトコル

nene-mcp は、stdio 上の改行区切り JSON-RPC で MCP の**サブセット**を実装しています。

## 対応するメソッド

| メソッド | 説明 |
| --- | --- |
| `initialize` | サーバー情報と capabilities を返す |
| `tools/list` | 組み込みツールとカタログのツールを一覧で返す |
| `tools/call` | ツール（組み込み、または HTTP 経由）を実行する |
| `notifications/initialized` | 受け付けるが、レスポンスは返さない |

対応していないメソッドには、JSON-RPC エラー `-32601` を返します。

## 組み込みツール

| 名前 | safety | 説明 |
| --- | --- | --- |
| `nene_mcp_about` | read | パッケージのバージョン、PHP のバージョン、解決済みのパス（シークレットは含まない） |

## ツール一覧の構造

各ツールには次の項目が含まれます:

- `name`、`title`、`description`
- `inputSchema`（JSON Schema）
- `annotations.readOnlyHint` — `safety: read` のとき `true`

## tools/call の結果

HTTP 経由のツールは、構造化コンテンツを返します:

```json
{
  "statusCode": 200,
  "requestId": "...",
  "body": { }
}
```

HTTP エラーの場合は `isError: true` になりますが、構造化コンテンツも返されます。

## トランスポートと接続の失敗

TCP/HTTP 層でリクエストを完了できない場合（接続拒否、DNS の失敗、タイムアウト）、`tools/call` は `statusCode` を持つ `result` オブジェクトではなく、短いメッセージを付けた JSON-RPC **エラー**（通常は `-32603`）を返します。到達可能なホストからの HTTP 4xx/5xx レスポンスでは、`isError: true` とともに構造化コンテンツが返るため、これとは異なります。

書き込みツールを有効にする前に、[カタログのスモークテスト](/ja/howto/catalog-smoke-test) で `NENE_MCP_API_BASE_URL` を確認してください。

## プロトコルバージョン

`initialize` は `protocolVersion: 2024-11-05` を返します。
