# MCP プロトコル

nene-mcp は、stdio 上の改行区切り JSON-RPC で MCP の**サブセット**を実装しています。対応する主なメソッドは `initialize`、`tools/list`、`tools/call` です。

組み込みツールは、読み取り専用の `nene_mcp_about` です。HTTP ツールは structured content に `statusCode` と `body` を返します。

プロトコルバージョン: `2024-11-05`
