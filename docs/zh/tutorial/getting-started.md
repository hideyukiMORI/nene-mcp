# 入门

nene-mcp 通过与 NENE2 兼容的工具目录，为任意 HTTP API 添加 **stdio MCP** 支持。

## 前提条件

- PHP **8.2+**
- [Composer](https://getcomposer.org/)
- MCP 主机（Cursor、Claude Desktop 等）

## 安装

```bash
composer require hideyukimori/nene-mcp
```

已在 [Packagist](https://packagist.org/packages/hideyukimori/nene-mcp) 发布。如需让 Field Trial 的结果更可预测，请设置版本约束：

```bash
composer require hideyukimori/nene-mcp:^0.1
```

请查看 [Packagist](https://packagist.org/packages/hideyukimori/nene-mcp) 或 [GitHub Releases](https://github.com/hideyukiMORI/nene-mcp/releases) 以获取最新 tag。如果文档中出现的版本比 Packagist 上的更新，在 Packagist 同步之前，请使用最新的**已发布** tag。

## 克隆开发环境

```bash
git clone https://github.com/hideyukiMORI/nene-mcp.git
cd nene-mcp
composer install
composer test
```

## Day 0——仅 about

在 `tools.json` 就绪之前，请省略 `NENE_MCP_TOOLS_JSON`。MCP 服务器启动后仅提供内置的只读工具 `nene_mcp_about`：

```bash
export NENE_MCP_API_BASE_URL=http://localhost:8080
printf '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}\n' | php vendor/bin/nene-mcp
```

## 下一步

- [Cursor 配置](/zh/tutorial/cursor-setup)
- [集成 NeNe](/zh/howto/integrate-nene)
- [环境变量](/zh/reference/environment-variables)
