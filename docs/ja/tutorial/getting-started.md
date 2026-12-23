# はじめに

nene-mcp は NENE2 互換のツールカタログを使って、任意の HTTP API に **stdio MCP** 対応を追加します。

## 前提条件

- PHP **8.2+**
- [Composer](https://getcomposer.org/)
- MCP ホスト（Cursor、Claude Desktop 等）

## インストール

```bash
composer require hideyukimori/nene-mcp
```

[Packagist](https://packagist.org/packages/hideyukimori/nene-mcp) で公開しています。再現性を高めるには、バージョン制約を指定します:

```bash
composer require hideyukimori/nene-mcp:^0.1
```

最新タグは [Packagist](https://packagist.org/packages/hideyukimori/nene-mcp) または [GitHub Releases](https://github.com/hideyukiMORI/nene-mcp/releases) を確認してください。ドキュメントに Packagist より新しいバージョンが載っている場合は、Packagist に反映されるまで、公開済みの最新タグを使ってください。

## 開発用の clone

```bash
git clone https://github.com/hideyukiMORI/nene-mcp.git
cd nene-mcp
composer install
composer test
```

## Day 0 — about のみ

`tools.json` ができるまでは `NENE_MCP_TOOLS_JSON` を省略します。この場合、MCP サーバーは組み込みの読み取り専用ツール `nene_mcp_about` だけで起動します:

```bash
export NENE_MCP_API_BASE_URL=http://localhost:8080
printf '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}\n' | php vendor/bin/nene-mcp
```

## 次のステップ

- [Cursor / MCP クライアント設定](/ja/tutorial/cursor-setup)
- [NeNe 連携](/ja/howto/integrate-nene)
- [環境変数](/ja/reference/environment-variables)
