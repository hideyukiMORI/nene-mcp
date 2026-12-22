# NeNe 目录模式

本页介绍将 `docs/api/openapi.yaml` 映射到 `docs/mcp/tools.json` 时的 NeNe 约定。nene-mcp **不含** NeNe 专用代码 — 这些模式来自 NeNe 的示例 REST API。

## 路径参数（`id_{param}`）

NeNe 常用 **键值路径段**，而非单纯的 OpenAPI `{param}` 路径段。

| OpenAPI path | 目录 `path` | `tools/call` 参数 |
| --- | --- | --- |
| `/todo/item/id_{id}` | `/todo/item/id_{id}` | `{ "id": "42" }` → HTTP `/todo/item/id_42` |

**常见错误：** 使用 `/todo/item/{id}` → NeNe 返回 **405**（路由需要 `id_{id}`）。

## 基础 URL 与 `URI_ROOT`

`NENE_MCP_API_BASE_URL` 是 NeNe 提供 HTTP 服务的源站加上可选的部署前缀。目录 `path` 追加在其后。

| NeNe 部署 | `NENE_MCP_API_BASE_URL` | 目录 path |
| --- | --- | --- |
| 根路径 | `http://localhost:8080` | `/health/index` |
| `URI_ROOT=/mybiz/` | `http://localhost:8080/mybiz` | `/health/index` |

不匹配时：health 或业务工具返回 HTTP **404** — 请检查 NeNe 的 `URI_ROOT` 和反向代理的路径前缀。

## Session Cookie 认证（TODO 示例）

NeNe 的 OpenAPI 在 `/todo/*` 上声明了 **`sessionCookie`**，而不是 Bearer。

nene-mcp 目前的行为：

- 设置 `NENE_MCP_BEARER_TOKEN` 时发送 **`Authorization: Bearer …`**
- **不**在 MCP 调用间保存 cookie

因此 **login → listTodos → createTodo** 在原版 NeNe 示例上**无法**仅靠 MCP 端到端完成。

## CSRF（`X-CSRF-Token`）

执行 TODO **写入**时，除 cookie 外，还需要把登录返回的令牌放在 **`X-CSRF-Token` 请求头**中发送。nene-mcp **不支持**该请求头。关于面向 AI 代理的可选 Bearer 认证，见 [NeNe #380](https://github.com/hideyukiMORI/NeNe/issues/380)。

## 写入工具与 login 引导

`safety: write` 需要在 env 中设置 Bearer 令牌（fail-closed）。如果 HTTP 登录端点是公开的且会忽略 Bearer 令牌，可用**占位 Bearer** 通过 fail-closed 检查。

MCP 参数中的账号密码会进入**AI 代理对话记录和主机日志** — 仅使用开发账号。

## 相关

- [集成 NeNe](/zh/howto/integrate-nene)
- [写入工具与 Bearer](/zh/howto/write-tools-bearer)
- [NeNe health 目录示例](/zh/howto/health-catalog-example)
