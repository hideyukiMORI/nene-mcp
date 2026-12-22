# Cursor / MCP 客户端配置

配置 MCP 主机，通过 stdio 启动 `vendor/bin/nene-mcp` 并传入环境变量。**必须使用绝对路径**。

## 带目录（典型）

```json
{
  "mcpServers": {
    "nene-mcp": {
      "command": "php",
      "args": ["/绝对路径/vendor/bin/nene-mcp"],
      "env": {
        "NENE_MCP_API_BASE_URL": "http://localhost:8080",
        "NENE_MCP_TOOLS_JSON": "/绝对路径/your-app/docs/mcp/tools.json"
      }
    }
  }
}
```

## 无目录 smoke

在 `tools.json` 就绪前省略 `NENE_MCP_TOOLS_JSON`。**不要**将它指向占位路径 — 文件不存在会导致 `tools/list` 整体失败。

::: tip 相对路径与 cwd
仅当 MCP 主机的 cwd 是项目根目录时，相对路径才可能有效；如果 cwd 不同（例如打开子目录或在 CI 中），就会找不到目录文件。提交到仓库的 `.cursor/mcp.json` 请使用**绝对路径**。
:::

## 写入工具

Bearer 仅放在 MCP 主机 `env` 中 — 切勿提交到 git。见 [写入工具与 Bearer](/zh/howto/write-tools-bearer)。

## 验证

1. MCP 服务器启动时 stderr 中没有堆栈跟踪
2. `tools/list` 返回 `nene_mcp_about`（配置了目录时，还会返回目录中的工具）
3. 对读取工具执行 `tools/call` 会返回 HTTP 状态码和 JSON 正文

## 前端 / Cursor 团队

仓库中的 `.cursor/mcp.json` 需要**每台机器的绝对路径**。请将 `/绝对路径` 替换为实际路径，或在文档中说明替换步骤。

## 相关

- [集成 NeNe](/zh/howto/integrate-nene)
- [NeNe 目录模式](/zh/howto/neene-catalog-patterns)
