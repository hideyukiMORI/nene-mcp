# アーキテクチャ

MCP クライアント ↔ stdio JSON-RPC ↔ `bin/nene-mcp` ↔ HTTP ↔ 対象のアプリ。

| コンポーネント | 役割 |
| --- | --- |
| `StdioMcpServer` | initialize / tools/list / tools/call |
| `JsonToolCatalog` | tools.json の読み込みと検証 |
| `NativeMcpHttpClient` | ベース URL への HTTP リクエストの送信（Bearer トークンは env から読み取り、リダイレクトには追従しない） |

設定項目については[環境変数](/ja/reference/environment-variables)を参照してください。
