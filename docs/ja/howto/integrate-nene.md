# NeNe 連携

nene-mcp に NeNe 専用コードはありません。NeNe は OpenAPI + `docs/mcp/tools.json` を提供するホストの一つです。

## 先に NeNe を起動する

nene-mcp のマニュアルは **動作中の NeNe HTTP アプリ** を前提としています。まだない場合:

1. NeNe を clone: [github.com/hideyukiMORI/NeNe](https://github.com/hideyukiMORI/NeNe)
2. プロジェクトルートで `composer install`
3. アプリを起動 — Docker（`compose.yaml`）またはホスト上の PHP。NeNe の `docs/development/docker.md` を参照
4. HTTP が応答することを確認（例: ベース URL で `GET /health/index`）

その後、**同一プロジェクト**（または同じ `vendor/` にアクセスできるブリッジリポジトリ）に nene-mcp を追加します:

```bash
composer require hideyukimori/nene-mcp:^0.1
```

## 前提条件

- ローカルで NeNe が動作している（Docker またはホスト上の PHP）
- Docker を使わずに NeNe を動かす場合は、ホストに PHP の **ext-intl** が必要（NeNe の Docker イメージには含まれている）
- MCP ホストの設定では、[Cursor 設定](/ja/tutorial/cursor-setup) のとおり **絶対パス** を使う

## 手順

1. OpenAPI ドキュメント付きの REST エンドポイントを公開（NeNe の規約）
2. `docs/mcp/tools.json` をコミット — NENE2 互換形式（[カタログリファレンス](/ja/reference/catalog-format)）。[health カタログ例](/ja/howto/health-catalog-example) から始められます
3. `vendor/bin/nene-mcp` と `tools.json` への **絶対パス** で MCP ホストを設定
4. 読み取りツールを [スモークテスト](/ja/howto/catalog-smoke-test) してから書き込みを有効化
5. NeNe TODO / セッションルートは [NeNe カタログパターン](/ja/howto/neene-catalog-patterns) を参照（パスパラメーター、`URI_ROOT`、セッション認証と Bearer 認証の違い）

::: warning カタログパスは絶対パス
`NENE_MCP_TOOLS_JSON` には **絶対パス** を指定してください。相対パスは MCP プロセスの cwd に依存し、Cursor がプロセスを起動するディレクトリによっては、`docs/mcp/tools.json` を解決できないことがあります。
:::

::: info NeNe セッション Cookie の制限
標準 NeNe サンプルは `/todo/*` を **セッション Cookie** で保護します。nene-mcp は **ステートレス Bearer プロキシ** で、MCP 呼び出し間に Cookie を保持しません。health などの公開された読み取りは動作します。サンプルの TODO モジュールでの **login → 一覧 → 作成** は、ホスト側の認証を変更しない限り最後まで動作しません。詳細: [NeNe カタログパターン](/ja/howto/neene-catalog-patterns)。
:::

## ベース URL（`NENE_MCP_API_BASE_URL`）

NeNe が実際に HTTP を提供する URL（`URI_ROOT` やリバースプロキシのプレフィックスを含む）と一致させます。例: `http://localhost:8080/mybiz/…` → `NENE_MCP_API_BASE_URL=http://localhost:8080/mybiz` とし、カタログの path は `/health/index` のままにします。プレフィックスが一致しないと **404** になります。[NeNe カタログパターン](/ja/howto/neene-catalog-patterns) を参照。

## エイリアス

| nene-mcp | NENE2 |
| --- | --- |
| `NENE_MCP_API_BASE_URL` | `NENE2_LOCAL_API_BASE_URL` |
| `NENE_MCP_TOOLS_JSON` | `NENE2_LOCAL_TOOLS_JSON` |

## 起動環境に不足がある場合

NeNe Docker や PHP 拡張の前提条件が原因で統合が進まない場合は **NeNe リポジトリ** に Issue を起票してください。nene-mcp のマニュアルが扱うのはブリッジだけです。

## 関連

- [その他のプラットフォーム](/ja/howto/other-platforms)
- [エコシステム](/ja/integrations/ecosystem)
- [NeNe カタログパターン](/ja/howto/neene-catalog-patterns)
