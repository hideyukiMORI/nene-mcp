# 書き込みツールと Bearer

カタログで `"safety": "write"` を指定したエントリには、MCP サーバーの環境変数 **`NENE_MCP_BEARER_TOKEN`** が必要です。

## Fail-closed デフォルト

Bearer トークンがない場合、`tools/call` は JSON-RPC エラーを返し、**HTTP リクエストを送信しません**:

```text
Write tool "myTool" requires bearer authentication. Set NENE_MCP_BEARER_TOKEN in the MCP server environment.
```

## トークンの置き場所

| OK | NG |
| --- | --- |
| MCP ホストの `env`（Cursor 等） | `tools.json` |
| MCP プロセスの OS 環境 | git コミット |
| シークレットマネージャ → 実行時 env | `nene_mcp_about` 出力 |

## トークンの取得

**OpenAPI の security scheme** に従います:

- **Bearer / JWT API**: 通常の認証フローでトークンを取得
- **NeNe TODO サンプル**: OpenAPI は **`sessionCookie`** — [NeNe カタログパターン](/ja/howto/neene-catalog-patterns) を参照（認証付きの TODO を MCP 経由で使うには、ホスト側の Bearer 対応か別の API が必要です）
- **`write` の login ツール**: HTTP の login ルートが公開されていても、env に Bearer トークンが必須 — Cookie 認証のホストでは、**プレースホルダ** の値を設定して fail-closed のチェックを通すこともできる

nene-mcp は、Bearer トークンの環境変数が設定されていれば、HTTP リクエストに `Authorization: Bearer …` を付与します。

## MCP 引数の資格情報

`tools/call` の引数で渡した `user_id` / `user_pass` は、**MCP ホストのログとエージェントのトランスクリプト** に残ります。開発専用のアカウントを使い、シークレットをカタログ JSON や git に含めないでください。

## 読み取りツール

`safety: read` のツールは、nene-mcp では Bearer を必要としません。ただし、環境変数を設定している場合は GET リクエストにも Bearer を送信します。

**Bearer 必須 GET:** read でも API が **401** を返すなら `NENE_MCP_BEARER_TOKEN` を設定してください。トークンがなくても nene-mcp は呼び出しをブロックしませんが、ホスト API 側の認証は適用されます。詳しくは [Bearer ネイティブ bridge 例](/ja/howto/bearer-native-bridge-example) を参照してください。

## safety ラベルと HTTP メソッド {#safety-label-vs-http-method}

fail-closed になるのは、カタログの **`safety` が `read` でないとき** だけです。認証の要否を OpenAPI から推論することはなく、ラベルは運用者が決めます。

| 誤り | 症状 |
| --- | --- |
| Bearer 必須の **POST** を `"safety": "read"` にする | env に Bearer がなくても HTTP リクエストが送信され、**401** が返る（JSON-RPC の fail-closed エラーにはならない） |
| 同じルートを `"safety": "write"` にする | env に Bearer がなければ、HTTP 送信前に JSON-RPC エラーになる |

**ルール:** データを変更するルートで Bearer 必須なら `write` を使う（または read のまま env Bearer を設定）。この誤りは、フィールドトライアル 262（FT262）以降の敵対的テストで確認されています（指摘 F-7）。

GET にセッション Cookie が必要なホストには、Bearer だけでは対応できません。[NeNe カタログパターン](/ja/howto/neene-catalog-patterns) を参照してください。

## 関連

- [セキュリティモデル](/ja/explanation/security-model)
- [環境変数](/ja/reference/environment-variables)
- [NeNe カタログパターン](/ja/howto/neene-catalog-patterns)
