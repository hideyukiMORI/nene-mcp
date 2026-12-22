# 范围与使命

nene-mcp 是面向 NeNe 生态系统和通用 HTTP 应用的**独立 Composer MCP 桥接器**。

## 使命

集成者只需运行 `composer require hideyukimori/nene-mcp` 并配置 MCP，**无需阅读源代码**，就能信赖其读写 HTTP 代理行为。

## 范围内

- stdio JSON-RPC MCP 服务器（`initialize`、`tools/list`、`tools/call`）
- 提交到仓库、与 NENE2 兼容的 `tools.json` 目录
- 将请求代理到“配置的基础 URL + 目录中的路径”的 HTTP 代理
- 内置的元数据工具 `nene_mcp_about`
- 写入工具 fail-closed、缓解经由重定向的 SSRF、目录校验

## 范围外

- 对 NeNe 框架核心的修改（请在 NeNe 仓库提交 Issue）
- 从 OpenAPI 自动生成 tools.json（由主机应用负责）
- stdio 以外的 MCP 传输方式（HTTP/SSE 服务器模式）
- 面向最终用户的 UI，或 MCP 错误消息的本地化
- **生产环境 API 网关 / 带 SLA 的托管 MCP 服务** — 参见[商业使用与生产环境适用范围](/explanation/commercial-use-and-scope)

## 理念

沿袭自 [NeNe](https://github.com/hideyukiMORI/NeNe)：

- 小巧、明确、便于审查
- 以 OpenAPI / 目录为契约
- 由 Issue 驱动变更，PR 范围保持精简
- MCP 是**插件式**的 Composer 包，而不是框架核心的一部分

## 相关内容

- [架构](/explanation/architecture)
- [生态系统](/integrations/ecosystem)
