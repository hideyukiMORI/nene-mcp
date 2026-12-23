# アーキテクチャ

```text
┌─────────────────┐     stdio JSON-RPC      ┌──────────────────┐
│  MCP client     │ ◄──────────────────────► │  bin/nene-mcp    │
│  (Cursor, etc.) │                         │  (PHP process)   │
└─────────────────┘                         └────────┬─────────┘
                                                     │ HTTP
                                                     ▼
                                            ┌──────────────────┐
                                            │  Your app        │
                                            │  (NeNe / other)  │
                                            └──────────────────┘
```

## コンポーネント

| コンポーネント | 役割 |
| --- | --- |
| `StdioMcpServer` | JSON-RPC ループ: initialize / tools/list / tools/call |
| `MergedCatalog` | 組み込みツール + 任意の JSON カタログ |
| `JsonToolCatalog` | `tools.json` の読み込みと検証 |
| `NativeMcpHttpClient` | ベース URL への HTTP リクエストの送信（Bearer トークンは env から読み取り、リダイレクトには追従しない） |

## ツール実行の流れ

1. MCP ホストが、ツール名と引数を付けて `tools/call` を送信する
2. サーバーがカタログからツールを解決する
3. **書き込み**ツールの場合、サーバーは `hasAuthentication()` を確認し、Bearer トークンがなければ呼び出しを失敗させる
4. サーバーがカタログの `source` から HTTP メソッドとパスを取得し、パスパラメーターを埋め込んでリクエストを送信する
5. サーバーがレスポンスを MCP の構造化コンテンツ（`statusCode`、`body` など）に包んで返す

## 設定

実行時の設定はすべて**環境変数**から読み込みます。パッケージに設定ファイルはありません。

設定項目については[環境変数](/ja/reference/environment-variables)を参照してください。
