# その他プラットフォーム

NENE2 互換カタログがあれば **任意の HTTP API** で同じ stdio ブリッジが使えます。

## PHP フレームワーク

| スタック | 方法 |
| --- | --- |
| Laravel / Symfony / CodeIgniter | `composer require hideyukimori/nene-mcp` の後、ベース URL を自分のアプリに向ける |
| 素の PHP | ブリッジ用リポジトリ、またはアプリ自体から `vendor/bin/nene-mcp` を実行する |

## その他の言語

Node、Python、Go などの API の隣で、nene-mcp を**サイドカーの PHP プロセス**として動かします:

1. API が、OpenAPI で文書化された REST エンドポイントを公開する
2. OpenAPI から `tools.json` を生成するか、手書きする
3. MCP ホストが `php /path/to/vendor/bin/nene-mcp` を起動する

## Pattern B — 素の PHP のブリッジ用リポジトリ

[Integration: other platforms（英語）](/integration/other-platforms) の Pattern B で、API とは別にブリッジ用ディレクトリを置くパターンです。これに対し Pattern A では、API のプロジェクト自体に Composer で nene-mcp をインストールします。Pattern B は、フレームワークを使わない環境で、フィールドトライアル 7（FT7）により検証済みです。**Bearer ネイティブ**な在庫管理 API の手順（NeNe のセッション Cookie との対比）は、[Bearer ネイティブ bridge 例](/ja/howto/bearer-native-bridge-example) を参照してください。

```text
my-api-bridge/
├── composer.json          # requires hideyukimori/nene-mcp
├── docs/mcp/tools.json
└── .cursor/mcp.json       # spawns vendor/bin/nene-mcp
```

API の言語は問いません。PHP 8.2+ が必要なのは MCP プロセスだけです。

## 目標としないこと

- nene-mcp は Laravel/Symfony 用のアダプタを内蔵しない
- nene-mcp は OpenAPI からカタログを自動生成しない（NENE2/NeNe のツールを使うか、JSON を手作業で保守する）

## 関連

- [NeNe 連携](/ja/howto/integrate-nene)
- [Bearer ネイティブ bridge 例](/ja/howto/bearer-native-bridge-example)
- [ツールカタログ JSON](/ja/reference/catalog-format)
