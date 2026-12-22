# カタログ smoke テスト

書き込みツールを公開する前に、MCP の接続設定を検証します。

## 1. about のみ

```bash
unset NENE_MCP_TOOLS_JSON
export NENE_MCP_API_BASE_URL=http://localhost:8080
printf '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}\n' | php vendor/bin/nene-mcp
```

表示されるツールが `nene_mcp_about` の 1 つだけであることを確認します。

## 2. カタログあり

```bash
export NENE_MCP_TOOLS_JSON=/ABS/PATH/docs/mcp/tools.json
printf '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"getHealthCheck","arguments":{}}}\n' \
  | php vendor/bin/nene-mcp
```

構造化コンテンツに `statusCode` と JSON の `body` が含まれることを確認します。

## 2b. ツール数チェック（部分カタログ防止）

`tools/list` の結果に、health だけでなく **チームが期待する業務ツールがすべて含まれているか** を確認します:

```bash
printf '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}\n' | php vendor/bin/nene-mcp \
  | php -r '$d=json_decode(stream_get_contents(STDIN),true); foreach($d["result"]["tools"] as $t){ if($t["name"]!=="nene_mcp_about") echo $t["name"],PHP_EOL; }'
```

在庫管理ツールや書き込みツールがこの一覧にない場合、エージェントからは呼び出せません。「MCP が使えます」と告知する前に、`tools.json` を修正して MCP の設定を再デプロイしてください。詳しくは [Bearer ネイティブ bridge 例](/ja/howto/bearer-native-bridge-example) を参照してください。

## 3. 自動化ハーネス

nene-mcp リポジトリで実行します:

```bash
tools/ft-runner.sh smoke /path/to/tools.json
tools/ft-runner.sh write-failclosed /tmp/ft-write
```

## よくある失敗

| 症状 | 考えられる原因 |
| --- | --- |
| 起動時に `tools/list` がエラーになる | カタログのパスが不正、またはカタログファイルがない |
| HTTP 接続が拒否される | アプリが起動していない、またはベース URL が誤っている |
| 名前の重複エラー | 2 つのツールが同じ `name` を使っている（v0.1.3+） |
| 読み取りツールが HTTP 401 を返す | GET に Bearer が必要 — `NENE_MCP_BEARER_TOKEN` を設定する（[Bearer ネイティブ bridge 例](/ja/howto/bearer-native-bridge-example)） |
| データを変更するツールが HTTP 401 を返し、JSON-RPC の Bearer エラーは出ない | POST/PUT に `safety: read` を指定している — `write` を使うか、`NENE_MCP_BEARER_TOKEN` を設定する（[safety ラベルと HTTP メソッド](/ja/howto/write-tools-bearer#safety-label-vs-http-method)） |
| エージェントが「ツールがない」と報告する | カタログの一部しかデプロイされていない — ツール数チェック（§2b）を実行する |
