# その他プラットフォーム

NENE2 互換カタログがあれば **任意の HTTP API** で同じ stdio ブリッジが使えます。

## PHP / 他言語

Laravel、Symfony、素の PHP では、`composer require` の後にベース URL を自分のアプリに向けます。Node/Python/Go API では PHP 8.2+ の MCP プロセスをサイドカーとして起動します。

## Pattern B

API とは別にブリッジ用ディレクトリを置くパターンです。API の言語は問わず、PHP が必要なのは MCP プロセスだけです。フレームワークを使わない環境で、フィールドトライアル 7（FT7）により検証済みです。

詳細: [英語版](/howto/other-platforms)（コード例）
