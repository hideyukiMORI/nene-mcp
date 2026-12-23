# NeNe 目录模式

本页介绍将 `docs/api/openapi.yaml` 映射到 `docs/mcp/tools.json` 时的 NeNe 约定。nene-mcp **不含** NeNe 专用代码 — 这些模式来自 NeNe 的示例 REST API。

## 路径参数（`id_{param}`）

NeNe 常用 **键值路径段**，而非单纯的 OpenAPI `{param}` 路径段。

| OpenAPI path | 目录 `path` | `tools/call` 参数 |
| --- | --- | --- |
| `/todo/item/id_{id}` | `/todo/item/id_{id}` | `{ "id": "42" }` → HTTP `/todo/item/id_42` |

nene-mcp 会将 `path` 中的每个 `{name}` 占位符替换为对应的参数值（经 URL 编码）。

**常见错误：** 按通用 OpenAPI 风格写成 `/todo/item/{id}` → NeNe 返回 **405**，因为路由需要 `id_{id}`。

```json
{
  "name": "getTodoById",
  "safety": "read",
  "source": {
    "type": "openapi",
    "operationId": "getTodo",
    "method": "GET",
    "path": "/todo/item/id_{id}"
  },
  "inputSchema": {
    "type": "object",
    "properties": { "id": { "type": "string" } },
    "required": ["id"],
    "additionalProperties": false
  }
}
```

另见[工具目录 JSON — 路径参数](/zh/reference/catalog-format)。

## 基础 URL 与 `URI_ROOT`

`NENE_MCP_API_BASE_URL` 是 NeNe 提供 HTTP 服务的**源（origin）+ 可选的部署前缀**。目录 `path` 追加在其后。

| NeNe 部署 | `NENE_MCP_API_BASE_URL` | 目录 path |
| --- | --- | --- |
| 根路径（`http://localhost:8080/health/index`） | `http://localhost:8080` | `/health/index` |
| 子目录 `URI_ROOT=/mybiz/` | `http://localhost:8080/mybiz` | `/health/index` |

**不匹配时的症状：** health 或业务工具返回 HTTP **404**，并带有 `isError: true` — 请检查 NeNe 的 `URI_ROOT` 和反向代理的路径前缀（见 [NeNe 部署文档](https://github.com/hideyukiMORI/NeNe)）。

**不要**在基础 URL 为主机根路径时只把前缀写进目录路径，除非这与 NeNe 的实际路由方式一致。

## 会话 cookie 认证（TODO 示例）

NeNe 的 OpenAPI 在 `/todo/*` 以及 `/session/login` 之后的调用上声明了 **`sessionCookie`**，而不是 Bearer。

nene-mcp 目前的行为：

- 设置 `NENE_MCP_BEARER_TOKEN` 时发送 **`Authorization: Bearer …`**
- **不**在 MCP `tools/call` 请求之间保存 `Set-Cookie`（无状态 HTTP）

因此，仅按文档构建的流程（**login → listTodos → createTodo**）在**原版 NeNe 示例**上无法仅靠 MCP 端到端完成：`sessionLogin` 可能返回 200，但下一次调用不带会话 cookie。

| 目标 | 可行做法 |
| --- | --- |
| health / 公开读取 | 按文档通过 MCP 即可使用 |
| 通过 MCP 使用 NeNe TODO 模块 | 在 NeNe 中添加兼容 Bearer 的认证，或使用面向 Bearer 令牌设计的主机/API |
| 自定义桥接器 | 不在 nene-mcp 的范围内，除非有 ADR 增加可选的 cookie 存储 |

这是**主机认证模型**的限制，而不是目录 JSON 的缺陷。

## NeNe 写入操作的 CSRF（`X-CSRF-Token`）

NeNe TODO 的 **POST/PUT/DELETE** 路由在 OpenAPI 中声明了 **`csrfToken`** 安全方案。登录后，API 会返回 `Data.csrfToken`，并要求变更类请求在携带会话 cookie 的同时发送以下请求头：

```http
X-CSRF-Token: <token from login>
```

**实测（FT215）：** 携带会话 cookie 但**没有** `X-CSRF-Token` 的 `POST /todo/index` → `CSRF-TOKEN-INVALID`。带上该请求头后，请求成功。

nene-mcp 目前的行为：

- **只**发送 `Authorization: Bearer …`（可选）和 `Content-Type` — **不支持** `X-CSRF-Token` 请求头
- **不会**将登录响应中的字段映射到后续请求的 HTTP 头
- 目录 JSON 没有用于设置单次请求头的字段

因此，即使会话 cookie 得以保存，**通过 MCP 调用 NeNe 写入工具仍无法通过 CSRF 检查**，除非主机增加仅使用 Bearer 的写入方式，或 nene-mcp 增加对请求头/cookie 的处理（除非有 ADR 增加，否则不在范围内）。

| 步骤 | NeNe 浏览器应用 | nene-mcp |
| --- | --- | --- |
| 登录 | 设置 cookie 并保存 CSRF 令牌 | `sessionLogin` 可能返回 `csrfToken`，但只出现在工具响应正文中 |
| 创建 todo | cookie + `X-CSRF-Token` | 没有 cookie 存储，也没有 CSRF 请求头 → **失败** |

关于面向 AI 代理的可选 Bearer 认证，见 [NeNe #380](https://github.com/hideyukiMORI/NeNe/issues/380)。

## 写入工具与 login 引导

标记为 `"safety": "write"` 的工具要求 MCP 进程的 env 中设置 `NENE_MCP_BEARER_TOKEN`；未设置时，会在**发送任何 HTTP 请求之前**被拦截（fail-closed）。

NeNe 的 `/session/login` 接受未认证的 POST，但如果 env 中没有 Bearer 令牌，nene-mcp 仍会拦截目录中的登录工具。如果主机的登录端点是公开的且会忽略 Bearer 令牌，运维人员可设置一个**占位**令牌来通过 fail-closed 检查。

**MCP 参数中的凭据：** `tools/call` 中的 `user_id` / `user_pass` 会出现在 AI 代理对话记录和主机日志中。开发环境中请优先使用通过 env 配置的测试账号；切勿提交密钥。

## 相关

- [集成 NeNe](/zh/howto/integrate-nene)
- [写入工具与 Bearer](/zh/howto/write-tools-bearer)
- [NeNe health 目录示例](/zh/howto/health-catalog-example)
