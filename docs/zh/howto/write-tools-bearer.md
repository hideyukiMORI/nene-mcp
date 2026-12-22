# 写入工具与 Bearer

目录中标记为 `"safety": "write"` 的条目需要在 MCP 服务器环境中设置 **`NENE_MCP_BEARER_TOKEN`**。

## Fail-closed 默认

未设置 Bearer 时，`tools/call` 返回 JSON-RPC 错误，并且**不发送 HTTP 请求**：

```text
Write tool "myTool" requires bearer authentication. Set NENE_MCP_BEARER_TOKEN in the MCP server environment.
```

## 令牌存放位置

| 可以 | 不可以 |
| --- | --- |
| MCP 主机 `env` 块 | `tools.json` |
| MCP 进程的操作系统环境变量 | git 提交 |
| 密钥管理器 → 运行时 env | `nene_mcp_about` 输出 |

## 获取令牌

按照你的 **OpenAPI 安全方案**中的定义获取令牌：

- **Bearer / JWT API**：通过你的认证流程获取令牌
- **NeNe TODO 示例**：OpenAPI 使用 **`sessionCookie`**，而不是 Bearer — 见 [NeNe 目录模式](/zh/howto/neene-catalog-patterns)
- **标记为 `write` 的 login 工具**：即使 HTTP 登录路由是公开的，仍须在 env 中设置 Bearer — 在基于 cookie 认证的主机上，引导阶段可使用**占位 Bearer** 以通过 fail-closed 检查

设置 env 后，nene-mcp 在 HTTP 请求中附加 `Authorization: Bearer …`。

## MCP 参数中的凭据

`tools/call` 中的 `user_id` / `user_pass` 会出现在 **MCP 主机日志和 AI 代理对话记录**中。请仅使用开发账号；切勿将密钥提交到目录 JSON 或 git。

## 读取工具

`safety: read` 工具在 nene-mcp 中不要求 Bearer（若设置了 env，GET 也会带 Bearer）。

**受 Bearer 保护的 GET：** 如果读取工具返回 401，仍须设置 `NENE_MCP_BEARER_TOKEN` — 见 [原生 Bearer 桥接示例](/zh/howto/bearer-native-bridge-example)。

## safety 标签与 HTTP 方法

仅当 `safety` 不是 `read` 时，nene-mcp 才会执行 fail-closed 检查。如果将受 Bearer 保护的 **POST** 标为 `"safety": "read"`，即使 env 中没有 Bearer 令牌，请求也会发出，随后 API 返回 **401**。需要 Bearer 的变更类路由应使用 **`write`**。从现场试验 262 起的对抗性探测中观察到了这种错误标注（发现项 F-7）。

要求会话 cookie 的 GET 请求无法仅靠 Bearer 通过认证 — 参见 [NeNe 目录模式](/zh/howto/neene-catalog-patterns)。

## 相关

- [安全模型](/zh/explanation/security-model)
- [环境变量](/zh/reference/environment-variables)
- [NeNe 目录模式](/zh/howto/neene-catalog-patterns)
