# カタログ smoke テスト

書き込みツールを公開する前に、MCP の接続設定を検証します。

## 1. about のみ

`NENE_MCP_TOOLS_JSON` を設定しない場合、表示されるツールは `nene_mcp_about` だけです。

## 2. カタログあり

読み取りツールの `tools/call` を実行し、構造化コンテンツに `statusCode` と JSON の `body` が含まれることを確認します。

## 2b. ツール数チェック（部分カタログ防止）

`tools/list` の結果に、health だけでなく **期待する業務ツール名がすべて含まれているか** を確認します。欠けているツールは、エージェントから呼び出せません。詳しくは [Bearer ネイティブ bridge 例](/ja/howto/bearer-native-bridge-example) を参照してください。

## よくある失敗

| 症状 | 考えられる原因 |
| --- | --- |
| 読み取りツールが HTTP 401 を返す | GET に Bearer が必要 — `NENE_MCP_BEARER_TOKEN` を設定する |
| エージェントが「ツールがない」と報告する | カタログの一部しかデプロイされていない — §2b のチェックを実行する |

詳しいコマンドは[英語版](/howto/catalog-smoke-test)を参照してください。
