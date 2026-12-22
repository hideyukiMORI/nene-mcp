# 環境変数

| 変数 | 必須 | 説明 |
| --- | --- | --- |
| `NENE_MCP_API_BASE_URL` | はい | REST API のベース URL（例: `http://localhost:8080`） |
| `NENE_MCP_TOOLS_JSON` | いいえ | カタログ JSON の絶対パス |
| `NENE_MCP_BEARER_TOKEN` | 書き込みツールでは必須 | 保護されたエンドポイント用の Bearer トークン |

## SMB / ステージングの運用者向け（任意）

| 変数 | デフォルト | 説明 |
| --- | --- | --- |
| `NENE_MCP_HTTP_TIMEOUT_SEC` | `10` | HTTP ストリームのタイムアウト秒数（`1`〜`120`。不正な値の場合は `10` になる） |
| `NENE_MCP_TLS_CA_FILE` | 未設定 | `https://` のベース URL に使う PEM 形式の CA バンドルの絶対パス（社内 / ステージング用の CA） |
| `NENE_MCP_LOG` | 未設定 | `stderr` を設定すると、HTTP 呼び出しごとに安全なログを 1 行 **stderr** に出力する（メソッド、パス、ステータス、所要時間のみ。Bearer やボディは決して出力しない） |

[SMB 導入チェックリスト](/ja/explanation/smb-adoption-checklist) を参照してください。

## NENE2 のエイリアス

互換性のため、次のエイリアスも使えます:

| nene-mcp | エイリアス |
| --- | --- |
| `NENE_MCP_API_BASE_URL` | `NENE2_LOCAL_API_BASE_URL` |
| `NENE_MCP_TOOLS_JSON` | `NENE2_LOCAL_TOOLS_JSON` |

## 動作に関する注意

- `NENE_MCP_TOOLS_JSON` を省略した場合 → 表示されるのは `nene_mcp_about` だけ
- カタログのパスが不正な場合 → `tools/list` が JSON-RPC エラーで失敗する
- Bearer トークンがツールのレスポンスやログに出力されることはない
- `NENE_MCP_LOG=stderr` は stdout には決して書き込まない（JSON-RPC の通信に混ざらない）

## 例（Cursor）

```json
"env": {
  "NENE_MCP_API_BASE_URL": "http://localhost:8080",
  "NENE_MCP_TOOLS_JSON": "/ABS/PATH/docs/mcp/tools.json",
  "NENE_MCP_HTTP_TIMEOUT_SEC": "30",
  "NENE_MCP_LOG": "stderr"
}
```

## 例（ステージング HTTPS + プライベート CA）

```json
"env": {
  "NENE_MCP_API_BASE_URL": "https://staging-api.example.internal",
  "NENE_MCP_TOOLS_JSON": "/ABS/PATH/docs/mcp/tools.json",
  "NENE_MCP_BEARER_TOKEN": "from-secret-store",
  "NENE_MCP_TLS_CA_FILE": "/etc/ssl/certs/internal-ca.pem",
  "NENE_MCP_HTTP_TIMEOUT_SEC": "45",
  "NENE_MCP_LOG": "stderr"
}
```
