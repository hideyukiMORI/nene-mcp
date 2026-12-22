# Cursor / MCP 客户端配置

配置 MCP 主机，通过 stdio 启动 `vendor/bin/nene-mcp` 并传入环境变量。

## 带目录（典型）

`php` 的 args 和 `NENE_MCP_TOOLS_JSON` 请使用**绝对路径**：

```json
{
  "mcpServers": {
    "nene-mcp": {
      "command": "php",
      "args": ["/ABS/PATH/vendor/bin/nene-mcp"],
      "env": {
        "NENE_MCP_API_BASE_URL": "http://localhost:8080",
        "NENE_MCP_TOOLS_JSON": "/ABS/PATH/your-app/docs/mcp/tools.json"
      }
    }
  }
}
```

## 无目录 smoke

在目录文件就绪前省略 `NENE_MCP_TOOLS_JSON`：

```json
{
  "mcpServers": {
    "nene-mcp": {
      "command": "php",
      "args": ["/ABS/PATH/vendor/bin/nene-mcp"],
      "env": {
        "NENE_MCP_API_BASE_URL": "http://localhost:8080"
      }
    }
  }
}
```

**不要**将 `NENE_MCP_TOOLS_JSON` 指向占位路径 — 文件不存在会导致 `tools/list` 整体失败。

::: tip 相对路径有时可用 — 但仍应避免
如果 MCP 主机启动时的 cwd 是你的项目根目录，`docs/mcp/tools.json` 可能**只在你的机器上**能够解析。打开子目录或 monorepo 包的团队成员，以及 cwd 不同的 CI 代理，会遇到**找不到目录文件**的问题，且不会出现 HTTP 错误。提交到仓库的 `.cursor/mcp.json` 模板请使用**绝对路径**，或在文档中说明每位开发者应如何替换为自己的路径。
:::

## 写入工具

当目录包含 `"safety": "write"` 条目时，Bearer 令牌仅添加到 MCP 主机的 env 块中 — 切勿提交到 git：

```json
"env": {
  "NENE_MCP_API_BASE_URL": "http://localhost:8080",
  "NENE_MCP_TOOLS_JSON": "/ABS/PATH/docs/mcp/tools.json",
  "NENE_MCP_BEARER_TOKEN": "your-session-token"
}
```

见 [写入工具与 Bearer](/zh/howto/write-tools-bearer)。

## 验证

1. MCP 服务器启动时 stderr 中没有堆栈跟踪
2. `tools/list` 返回 `nene_mcp_about`（配置了目录时，还会返回目录中的工具）
3. 对读取工具执行 `tools/call` 会返回 HTTP 状态码和 JSON 正文
