# エコシステム

nene-mcp は、hideyukiMORI の NeNe / NENE2 エコシステムを構成するプロジェクトの一つです。

| プロジェクト | 役割 | ドキュメント |
| --- | --- | --- |
| **NeNe** | 小さな PHP フレームワーク（リファレンスアプリ） | [GitHub](https://github.com/hideyukiMORI/NeNe) |
| **NENE2** | 本番向け PHP フレームワーク + OpenAPI + MCP ドキュメント | [hideyukimori.github.io/NENE2](https://hideyukimori.github.io/NENE2/ja/) |
| **nene-mcp** | スタンドアロンの stdio MCP ブリッジ（本パッケージ） | このサイト |
| **nene2-js** | NENE2 の JSON API 用 TypeScript クライアント | [hideyukimori.github.io/nene2-js](https://hideyukimori.github.io/nene2-js/ja/) |
| **nene2-python** | NENE2 の Python 移植版（機能は同等） | [GitHub](https://github.com/hideyukiMORI/nene2-python) |

## 境界

```text
Your HTTP API  ←—— nene-mcp (stdio MCP)  ←—— Cursor / Claude / agents
       ↑
  NENE2 / NeNe / Laravel / Node / …
```

- **NENE2** の担当は、PHP ランタイム、ルーティング、OpenAPI、Problem Details
- **nene2-js** の担当は、Node / ブラウザからの型付き fetch（MCP は担当しない）
- **nene-mcp** の担当は、stdio MCP トランスポートと HTTP プロキシ（フレームワークのコアは担当しない）

## インストール対応表

| 目的 | パッケージ |
| --- | --- |
| Cursor の MCP からローカル API を使う | `composer require hideyukimori/nene-mcp` |
| PHP の API フレームワーク | `composer require hideyukimori/nene2` |
| NENE2 REST 用の TS クライアント | `npm i @hideyukimori/nene2-client` |

## 相互リンク

連携について文書化するときは、フレームワークの内部仕様を重複して書かず、関連プロジェクトのドキュメントにリンクしてください。
