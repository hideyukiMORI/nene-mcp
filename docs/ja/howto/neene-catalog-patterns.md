# NeNe カタログパターン

`docs/api/openapi.yaml` を `docs/mcp/tools.json` にマッピングするときの NeNe 固有の規約を説明します。nene-mcp に NeNe 専用コードはなく、ここで紹介するパターンは NeNe のサンプル REST API に基づいています。

## パスパラメータ（`id_{param}`）

NeNe では、OpenAPI の `{param}` だけのセグメントではなく、**key-value 形式のパスセグメント** をよく使います。

| OpenAPI path | カタログ `path` | `tools/call` 引数 |
| --- | --- | --- |
| `/todo/item/id_{id}` | `/todo/item/id_{id}` | `{ "id": "42" }` → HTTP `/todo/item/id_42` |

nene-mcp は `path` 内の `{name}` を、URL エンコードした引数の値に置き換えます。

**よくある誤り:** 一般的な OpenAPI の書き方で `/todo/item/{id}` と書くと、NeNe のルートは `id_{id}` を期待するため **405** が返ります。

## ベース URL と `URI_ROOT`

`NENE_MCP_API_BASE_URL` は NeNe が HTTP を提供する **オリジン + デプロイ prefix（ある場合）** です。その後ろにカタログの `path` が連結されます。

| NeNe デプロイ | `NENE_MCP_API_BASE_URL` | カタログ path |
| --- | --- | --- |
| ルート | `http://localhost:8080` | `/health/index` |
| `URI_ROOT=/mybiz/` | `http://localhost:8080/mybiz` | `/health/index` |

**不一致の症状:** health や業務 API が **404**（`isError: true`）— NeNe の `URI_ROOT` とリバースプロキシの prefix を確認してください。

## セッション Cookie 認証（TODO サンプル）

NeNe の OpenAPI では、`/todo/*` に **`sessionCookie`** が宣言されています（Bearer ではありません）。

現在の nene-mcp の動作は次のとおりです:

- `NENE_MCP_BEARER_TOKEN` があるとき **`Authorization: Bearer …`** を送信
- MCP 呼び出し間で **`Set-Cookie` を保持しない**（ステートレス HTTP）

そのため **login → listTodos → createTodo** の多段フローは、標準の NeNe サンプルのままでは MCP 経由で **最後まで動作しません**。

| 目的 | 現実的な方法 |
| --- | --- |
| health などの公開された読み取り | ドキュメントのとおり MCP で利用できる |
| NeNe TODO を MCP 経由で使う | NeNe 側で Bearer 対応を追加、または Bearer 前提の API を使う |

## CSRF（`X-CSRF-Token`）

NeNe の TODO への**書き込み**には、OpenAPI の定義上 **`csrfToken`** が必須です。login 応答の `Data.csrfToken` を **`X-CSRF-Token` ヘッダ** に入れ、セッション Cookie と一緒に送る必要があります。

nene-mcp は **CSRF ヘッダを送れず**、login 応答のトークンを次の HTTP リクエストに載せることもできません。Cookie 問題に加え、**書き込みは CSRF でも失敗**します。エージェント向けの任意の Bearer 認証については [NeNe #380](https://github.com/hideyukiMORI/NeNe/issues/380) を参照してください。

## 書き込みツールと login ブートストラップ

`safety: write` のツールには、env の Bearer トークンが必須です（fail-closed）。NeNe の `/session/login` は未認証の POST を受け付けますが、カタログの login ツールも Bearer がなければ **HTTP 送信前に拒否**されます。login が公開されていて、その login エンドポイントが Bearer トークンを無視するホストに限り、**プレースホルダの Bearer トークン** を設定して fail-closed のチェックを通す方法があります。

**MCP 引数の資格情報:** `user_id` / `user_pass` はエージェントのトランスクリプトとホストのログに残ります。開発専用のテストアカウントを使い、シークレットを git にコミットしないでください。

## 関連

- [NeNe 連携](/ja/howto/integrate-nene)
- [書き込みツールと Bearer](/ja/howto/write-tools-bearer)
- [NeNe health カタログ例](/ja/howto/health-catalog-example)
