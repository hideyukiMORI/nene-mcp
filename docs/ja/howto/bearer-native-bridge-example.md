# Bearer ネイティブ bridge 例

API がセッション Cookie ではなく **`Authorization: Bearer`** を使う場合は、env に設定した固定トークンで **認証付きの読み取りと書き込み** を MCP 経由で実行できます。Cookie ベースのホストについては、[NeNe カタログパターン](/ja/howto/neene-catalog-patterns) を参照してください。

## 要点

1. [その他プラットフォーム](/ja/howto/other-platforms) で説明しているサイドカー構成を使う
2. トークンは **MCP ホストの env** にだけ置く（`tools.json` や git には決して置かない）
3. **`safety: read` でも API が Bearer 必須なら** `NENE_MCP_BEARER_TOKEN` を設定する（未設定だと API が 401 を返す）
4. トークン発行 API を `write` にした場合も、Bearer が未設定なら HTTP 送信前に拒否される（fail-closed）。全文は[英語版](/howto/bearer-native-bridge-example)を参照

## 関連

- [書き込みツールと Bearer](/ja/howto/write-tools-bearer)
- [カタログのスモークテスト](/ja/howto/catalog-smoke-test)
