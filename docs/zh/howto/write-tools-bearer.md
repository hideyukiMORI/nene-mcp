# 写入工具与 Bearer

目录中标记为 `"safety": "write"` 的条目需要在 MCP 服务器环境中设置 **`NENE_MCP_BEARER_TOKEN`**。

## 默认 fail-closed

未设置 Bearer 时，`tools/call` 返回 JSON-RPC 错误，并且**不发送 HTTP 请求**：

```text
Write tool "myTool" requires bearer authentication. Set NENE_MCP_BEARER_TOKEN in the MCP server environment.
```

这样可以防止运维人员忘记配置认证时，在不知不觉中发生匿名写入。

## 令牌存放位置

| 可以 | 不可以 |
| --- | --- |
| MCP 主机 `env` 块（Cursor、Claude Desktop） | `tools.json` |
| MCP 进程的操作系统环境变量 | git 提交 |
| 密钥管理器 → 运行时 env | `nene_mcp_about` 输出 |

## 获取令牌

按照你的 **OpenAPI 安全方案**中的定义获取令牌：

- **Bearer / JWT API**：通过你的认证流程获取令牌
- **NeNe 示例 TODO 模块**：OpenAPI 使用 **`sessionCookie`**，而不是 Bearer——见 [NeNe 目录模式](/zh/howto/neene-catalog-patterns)（要通过 MCP 使用需认证的 TODO，主机侧须支持 Bearer，或改用其他 API）
- **标记为 `write` 的 login 工具**：即使 HTTP 登录路由是公开的，仍须在 env 中设置 Bearer——在基于 cookie 认证的主机上，引导阶段可使用**占位 Bearer** 以通过 fail-closed 检查

设置 env 后，nene-mcp 在 HTTP 请求中附加 `Authorization: Bearer …`。

## MCP 参数中的凭据

在 `tools/call` 参数中接收密码的登录或写入工具，会将这些值暴露给 **MCP 主机日志和 AI 智能体对话记录**。请仅使用开发账号；切勿将密钥提交到目录 JSON 或 git。

## 读取工具

`safety: read` 工具在 nene-mcp 中不要求 Bearer（若设置了 env，GET 也会带 Bearer）。

**受 Bearer 保护的 GET：** 如果 API 对读取工具返回 **401**，仍须设置 `NENE_MCP_BEARER_TOKEN`——缺少令牌时 nene-mcp 不会拦截调用，但主机 API 仍会强制认证。见 [原生 Bearer 桥接示例](/zh/howto/bearer-native-bridge-example)。

## safety 标签与 HTTP 方法 {#safety-label-vs-http-method}

仅当目录中的 `safety` **不是** `read` 时，nene-mcp 才会执行 fail-closed 检查。它**不会**从 OpenAPI 推断认证要求——该标签由运维人员定义。

| 错误 | MCP 行为 | 症状 |
| --- | --- | --- |
| `POST` / `PUT` / `PATCH` / `DELETE` 标为 `"safety": "read"`，但 API 要求 Bearer | **即使** env 中没有 Bearer 令牌，也会发送 HTTP 请求 | HTTP **401**、`isError: true`——不触发 JSON-RPC fail-closed |
| 同一路由标为 `"safety": "write"` | env 中没有 Bearer 时，在发送 HTTP 之前拦截 | JSON-RPC 错误：requires bearer authentication |

**规则：** 对于变更类路由，`safety` 应与 API 实际执行的认证方式一致，而不是依据业务语义上的“只读”。需要 Bearer 的变更类路由应使用 `"safety": "write"`（或者，即使标为 read，也要设置 `NENE_MCP_BEARER_TOKEN`——与受保护的 GET 相同）。

自 Field Trial 262 起，在对抗性探测中观察到了这种错误标注（发现项 F-7）。

要求会话 cookie 的 GET 请求无法仅靠 Bearer 通过认证——参见 [NeNe 目录模式](/zh/howto/neene-catalog-patterns)。

## 相关内容

- [安全模型](/zh/explanation/security-model)
- [环境变量](/zh/reference/environment-variables)
- [NeNe 目录模式](/zh/howto/neene-catalog-patterns)
