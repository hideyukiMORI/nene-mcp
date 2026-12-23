# セキュリティモデル

nene-mcp は、信頼できるベース URL に接続する**ローカル開発用の MCP ブリッジ**としての利用を想定しています。脅威モデルは、設定ミスとカタログの誤りを主な対象とします。

**商用導入の境界**（開発者ツールか、本番ゲートウェイか）については、[商用利用と本番利用の範囲](/ja/explanation/commercial-use-and-scope) を参照してください。

## デフォルトの動作

| 制御 | 動作 |
| --- | --- |
| 書き込みツール | `NENE_MCP_BEARER_TOKEN` がなければ拒否する（フェイルクローズ） |
| HTTP リダイレクト | 無効（`follow_location = 0`）— リダイレクト経由の内部ホストへの SSRF を防ぐ |
| 重複するツール名 | カタログの読み込み時に拒否（v0.1.3+） |
| 不正な `safety` 値 | カタログの読み込み時に拒否 — `read` または `write` でなければならない（v0.1.7+） |
| シークレット | Bearer は env にのみ置き、カタログや `nene_mcp_about` には決して含めない |
| stderr への HTTP ログ | オプトイン（`NENE_MCP_LOG=stderr`）。メソッド / パス / ステータス / 所要時間のみで、Bearer やボディは出力しない |
| JSON-RPC エラー | 安全なメッセージのみ。stdout にスタックトレースを出さない |

## SSRF に関する考慮事項

- カタログのパスは、設定されたベース URL の後ろに連結される
- カタログのパスに絶対 URL を書いた場合は、ベースホストへの不正な形式のリクエストになる（任意のホストから取得することはない）
- リダイレクトへの追従は、Field Trial 3（FT3）の指摘を受けて無効化した

## 運用者の責任

- Bearer トークンを git やカタログ JSON に含めない
- 本番に近い Field Trial では、パッケージのバージョンを固定する
- MCP の設定を共有する前に、`safety: write` のエントリをレビューする
- `nene_mcp_about` は、運用者のデバッグ用に `catalogPath`（`tools.json` のファイルシステム上のパス）を含むことがある。シークレットではないが、パスの開示が問題になる場合は、共有する MCP 設定からカタログのパスを除く
- `safety` を HTTP メソッドと OpenAPI の認証に合わせる — Bearer で保護された POST に `read` を付けない（[書き込みツールと Bearer](/ja/howto/write-tools-bearer#safety-label-vs-http-method)）

## 報告

リポジトリの `SECURITY.md` を参照してください。実装者は[セキュリティポリシー](https://github.com/hideyukiMORI/nene-mcp/blob/main/docs/development/security-policy.md)も読んでください。

Field Trial では、3 回に 1 回セキュリティレビューを行います（`N % 3 == 0`、`N` は FT 番号）。

## 関連

- [書き込みツールと Bearer](/ja/howto/write-tools-bearer)
- [Field Trial](/ja/contributing/field-trials)
