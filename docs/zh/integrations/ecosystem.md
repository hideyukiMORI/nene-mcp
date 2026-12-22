# Ecosystem map

nene-mcp 是 hideyukiMORI 的 NeNe / NENE2 生态系统的组成部分。

| 项目 | 作用 | 文档 |
| --- | --- | --- |
| **NeNe** | 小型 PHP 框架（参考应用） | [GitHub](https://github.com/hideyukiMORI/NeNe) |
| **NENE2** | 可用于生产环境的 PHP 框架 + OpenAPI + MCP 文档 | [hideyukimori.github.io/NENE2](https://hideyukimori.github.io/NENE2/) |
| **nene-mcp** | 独立的 stdio MCP 桥接器（本包） | 当前文档 |
| **nene2-js** | 用于 NENE2 JSON API 的 TypeScript 客户端 | [hideyukimori.github.io/nene2-js](https://hideyukimori.github.io/nene2-js/) |
| **nene2-python** | NENE2 的 Python 移植版（功能对等） | [GitHub](https://github.com/hideyukiMORI/nene2-python) |

## Boundaries

```text
Your HTTP API  ←—— nene-mcp (stdio MCP)  ←—— Cursor / Claude / agents
       ↑
  NENE2 / NeNe / Laravel / Node / …
```

- **NENE2** 负责 PHP 运行时、路由、OpenAPI 和 Problem Details
- **nene2-js** 负责在 Node/浏览器中进行带类型的 fetch 请求，不负责 MCP
- **nene-mcp** 负责 stdio MCP 传输和 HTTP 代理，不负责框架核心

## Install matrix

| 目标 | 包 |
| --- | --- |
| 在 Cursor 中通过 MCP 访问本地 API | `composer require hideyukimori/nene-mcp` |
| PHP API 框架 | `composer require hideyukimori/nene2` |
| 用于 NENE2 REST 的 TS 客户端 | `npm i @hideyukimori/nene2-client` |

## Cross-links

编写集成文档时，请链接到相关项目的文档，而不要重复说明框架的内部细节。
