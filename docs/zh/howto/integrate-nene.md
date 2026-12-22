# 集成 NeNe

nene-mcp **没有** NeNe 专用代码。NeNe 只是提供 OpenAPI 文档和 `docs/mcp/tools.json` 的主机应用之一。

## 先启动 NeNe

nene-mcp 文档假设 **NeNe HTTP 应用已在运行**。若尚未部署：

1. 克隆 NeNe：[github.com/hideyukiMORI/NeNe](https://github.com/hideyukiMORI/NeNe)
2. 在项目根目录执行 `composer install`
3. 启动应用 — Docker（`compose.yaml`）或本机的 PHP 环境；见 NeNe `docs/development/docker.md`
4. 确认 HTTP 可用（例如对基础 URL 执行 `GET /health/index`）

然后在**同一项目**中（或在能访问同一 `vendor/` 的桥接仓库中）添加 nene-mcp：

```bash
composer require hideyukimori/nene-mcp:^0.1
```

## 前提

- 本地运行的 NeNe（Docker 或本机 PHP）
- 不使用 Docker 运行 NeNe 时，主机上需要 PHP **ext-intl**（NeNe Docker 镜像已包含它）
- MCP 主机配置使用 **绝对路径**（[Cursor 配置](/zh/tutorial/cursor-setup)）

## 步骤

1. 公开带有 OpenAPI 文档的 REST 端点（NeNe 约定）。
2. 提交 `docs/mcp/tools.json` — 采用与 NENE2 兼容的格式（[目录参考](/zh/reference/catalog-format)）。可从 [health 示例](/zh/howto/health-catalog-example) 开始。
3. 在 MCP 主机中配置 `vendor/bin/nene-mcp` 与 `tools.json` 的 **绝对路径**。
4. 在启用写入工具前对读取工具做[冒烟测试](/zh/howto/catalog-smoke-test)。
5. 对于 NeNe TODO / 会话路由，请参阅 [NeNe 目录模式](/zh/howto/neene-catalog-patterns)（路径参数、`URI_ROOT`、会话与 Bearer 的区别）。

::: warning 目录路径须为绝对路径
`NENE_MCP_TOOLS_JSON` 请使用 **绝对路径**。相对路径取决于 MCP 进程的工作目录，Cursor 启动时可能无法解析 `docs/mcp/tools.json`。
:::

::: info NeNe Session Cookie 限制
原版 NeNe 示例用**会话 cookie** 保护 `/todo/*`。nene-mcp 是 **无状态 Bearer 代理**，不在 MCP 调用间保存 cookie。health 等公开读取接口可以使用；但如果不修改主机侧认证，示例 TODO 模块上的**登录 → 列表 → 创建**多步流程无法端到端完成。详见 [NeNe 目录模式](/zh/howto/neene-catalog-patterns)。
:::

## 基础 URL（`NENE_MCP_API_BASE_URL`）

须与 NeNe 实际提供 HTTP 的地址一致（含 `URI_ROOT` 或反向代理前缀）。例：`NENE_MCP_API_BASE_URL=http://localhost:8080/mybiz`，目录中的路径仍写为 `/health/index`。前缀错误 → **404**。见 [NeNe 目录模式](/zh/howto/neene-catalog-patterns)。

## 环境变量别名

| nene-mcp | NENE2 别名 |
| --- | --- |
| `NENE_MCP_API_BASE_URL` | `NENE2_LOCAL_API_BASE_URL` |
| `NENE_MCP_TOOLS_JSON` | `NENE2_LOCAL_TOOLS_JSON` |

## 启动 NeNe 时的问题

如果 NeNe Docker 或扩展的前置条件阻碍了集成，请在 **NeNe 仓库**提交 Issue — nene-mcp 的文档只涵盖桥接器。

## 相关

- [其他平台](/zh/howto/other-platforms)
- [生态系统地图](/zh/integrations/ecosystem)
- [NeNe 目录模式](/zh/howto/neene-catalog-patterns)
