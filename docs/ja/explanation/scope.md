# スコープとミッション

nene-mcp は、NeNe エコシステムと汎用 HTTP アプリ向けの**スタンドアロンの Composer MCP ブリッジ**です。

## ミッション

導入する開発者が `composer require hideyukimori/nene-mcp` を実行して MCP を設定するだけで、**ソースを読まずに**、読み取り / 書き込みの HTTP プロキシ動作を信頼して使えることを目指します。

## 対象

- stdio JSON-RPC の MCP サーバー（`initialize`、`tools/list`、`tools/call`）
- リポジトリにコミットされた、NENE2 互換の `tools.json` カタログ
- 設定されたベース URL + カタログのパスへの HTTP プロキシ
- 組み込みのメタデータツール `nene_mcp_about`
- fail-closed の書き込みツール、リダイレクト経由の SSRF の緩和、カタログの検証

## 対象外

- NeNe フレームワークのコアの変更（NeNe リポジトリに Issue を起票してください）
- OpenAPI から tools.json への自動コード生成（ホスト側の責任）
- stdio 以外の MCP トランスポート（HTTP/SSE サーバーモード）
- エンドユーザー向け UI、MCP エラーメッセージのローカライズ
- **本番 API ゲートウェイ / SLA 付きのホスト型 MCP サービス** — [商用利用と本番利用の範囲](/ja/explanation/commercial-use-and-scope) を参照

## 設計思想

[NeNe](https://github.com/hideyukiMORI/NeNe) から受け継いでいます:

- 小さく、明示的で、レビューしやすい
- OpenAPI / カタログを契約とする
- Issue 駆動の変更と、範囲を絞った PR
- MCP はフレームワークのコアではなく、**プラグイン形式**の Composer パッケージとする

## 関連

- [アーキテクチャ](/ja/explanation/architecture)
- [エコシステム](/ja/integrations/ecosystem)
