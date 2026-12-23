# NeNe カタログパターン

`docs/api/openapi.yaml` を `docs/mcp/tools.json` にマッピングするときの NeNe 固有の規約を説明します。nene-mcp に NeNe 専用コードはなく、ここで紹介するパターンは NeNe のサンプル REST API に基づいています。

## パスパラメーター（`id_{param}`）

NeNe では、OpenAPI の `{param}` だけのセグメントではなく、**key-value 形式のパスセグメント** をよく使います。

| OpenAPI path | カタログ `path` | `tools/call` 引数 |
| --- | --- | --- |
| `/todo/item/id_{id}` | `/todo/item/id_{id}` | `{ "id": "42" }` → HTTP `/todo/item/id_42` |

nene-mcp は `path` 内の `{name}` を、URL エンコードした引数の値に置き換えます。

**よくある誤り:** 一般的な OpenAPI の書き方で `/todo/item/{id}` と書くと、NeNe のルートは `id_{id}` を期待するため **405** が返ります。

```json
{
  "name": "getTodoById",
  "safety": "read",
  "source": {
    "type": "openapi",
    "operationId": "getTodo",
    "method": "GET",
    "path": "/todo/item/id_{id}"
  },
  "inputSchema": {
    "type": "object",
    "properties": { "id": { "type": "string" } },
    "required": ["id"],
    "additionalProperties": false
  }
}
```

[ツールカタログ JSON — パスパラメーター](/ja/reference/catalog-format) も参照してください。

## ベース URL と `URI_ROOT`

`NENE_MCP_API_BASE_URL` は NeNe が HTTP を提供する **オリジン + デプロイ先のプレフィックス（ある場合）** です。その後ろにカタログの `path` が連結されます。

| NeNe デプロイ | `NENE_MCP_API_BASE_URL` | カタログ path |
| --- | --- | --- |
| ルート（`http://localhost:8080/health/index`） | `http://localhost:8080` | `/health/index` |
| サブディレクトリ `URI_ROOT=/mybiz/` | `http://localhost:8080/mybiz` | `/health/index` |

**不一致の症状:** health や業務ツールが HTTP **404**（`isError: true`）を返す — NeNe の `URI_ROOT` とリバースプロキシのプレフィックスを確認してください（[NeNe のデプロイ関連ドキュメント](https://github.com/hideyukiMORI/NeNe) を参照）。

NeNe の実際のルーティングがそうなっている場合を除き、ベース URL をホストのルートにしたまま、カタログの path にだけプレフィックスを付けることは**しないでください**。

## セッション Cookie 認証（TODO サンプル）

NeNe の OpenAPI では、`/todo/*` と、`/session/login` に続く呼び出しに **`sessionCookie`** が宣言されています（Bearer ではありません）。

現在の nene-mcp の動作は次のとおりです:

- `NENE_MCP_BEARER_TOKEN` があるとき **`Authorization: Bearer …`** を送信
- MCP 呼び出し間で **`Set-Cookie` を保持しない**（ステートレス HTTP）

そのため、ドキュメントだけを見て組み立てた **login → listTodos → createTodo** の多段フローは、**標準の NeNe サンプル**のままでは MCP 経由で **最後まで動作しません**。`sessionLogin` は 200 を返すことがありますが、次の呼び出しにはセッション Cookie が付きません。

| 目的 | 現実的な方法 |
| --- | --- |
| health などの公開された読み取り | ドキュメントのとおり MCP で利用できる |
| NeNe TODO を MCP 経由で使う | NeNe 側で Bearer 対応を追加、または Bearer 前提のホスト / API を使う |
| 独自のブリッジ | ADR で任意の Cookie 保存機能が追加されない限り、nene-mcp の対象外 |

これは**ホストの認証モデル**による制限であり、カタログ JSON の不具合ではありません。

## CSRF（`X-CSRF-Token`）

NeNe の TODO の **POST/PUT/DELETE** ルートには、OpenAPI の定義上 **`csrfToken`** が必須です。login 後、API は `Data.csrfToken` を返します。データを変更するリクエストでは、セッション Cookie と一緒に次のヘッダーを送る必要があります:

```http
X-CSRF-Token: <token from login>
```

**確認された動作（FT215）:** セッション Cookie を付けても `X-CSRF-Token` **なし**で `POST /todo/index` を呼ぶと、`CSRF-TOKEN-INVALID` になります。ヘッダーを付けると成功します。

現在の nene-mcp の動作は次のとおりです:

- 送信するのは `Authorization: Bearer …`（任意）と `Content-Type` **だけ**で、`X-CSRF-Token` ヘッダーには**対応していない**
- login レスポンスのフィールドを、後続の HTTP ヘッダーに**引き継がない**
- カタログ JSON には、リクエストごとのヘッダーを指定するフィールドがない

そのため、仮にセッション Cookie を保持できたとしても、ホスト側に Bearer だけで使える書き込みを追加するか、nene-mcp にヘッダー / Cookie を扱う仕組みを追加するか（ADR で追加されない限り対象外）のどちらかを行わない限り、**MCP 経由の NeNe の書き込みツールは CSRF チェックでも失敗します**。

| 手順 | NeNe のブラウザアプリ | nene-mcp |
| --- | --- | --- |
| login | Cookie を設定し、CSRF トークンを保存する | `sessionLogin` が `csrfToken` を返すことはあるが、ツールのレスポンスボディに含まれるだけ |
| TODO の作成 | Cookie + `X-CSRF-Token` | Cookie の保存も CSRF ヘッダーもない → **失敗** |

エージェント向けの任意の Bearer 認証については [NeNe #380](https://github.com/hideyukiMORI/NeNe/issues/380) を参照してください。

## 書き込みツールと login ブートストラップ

`"safety": "write"` のツールには、MCP プロセスの env に `NENE_MCP_BEARER_TOKEN` が必須です。設定されていなければ、**HTTP リクエストの送信前に**拒否されます（フェイルクローズ）。NeNe の `/session/login` は未認証の POST を受け付けますが、カタログの login ツールも Bearer がなければ **HTTP 送信前に拒否**されます。login が公開されていて、その login エンドポイントが Bearer トークンを無視するホストに限り、**プレースホルダーの Bearer トークン** を設定してフェイルクローズのチェックを通す方法があります。

**MCP 引数の認証情報:** `tools/call` の `user_id` / `user_pass` はエージェントのトランスクリプトとホストのログに残ります。開発環境では env で設定したテストアカウントを使い、シークレットは決してコミットしないでください。

## 関連

- [NeNe 連携](/ja/howto/integrate-nene)
- [書き込みツールと Bearer](/ja/howto/write-tools-bearer)
- [NeNe health カタログ例](/ja/howto/health-catalog-example)
