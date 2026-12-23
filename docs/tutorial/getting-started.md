# Getting started

nene-mcp uses a NENE2-compatible tool catalog to add **stdio MCP** support to any HTTP API.

## Prerequisites

- PHP **8.2+**
- [Composer](https://getcomposer.org/)
- An MCP host (Cursor, Claude Desktop, etc.)

## Install

```bash
composer require hideyukimori/nene-mcp
```

Published on [Packagist](https://packagist.org/packages/hideyukimori/nene-mcp). Set a version constraint for more predictable Field Trials:

```bash
composer require hideyukimori/nene-mcp:^0.1
```

Check [Packagist](https://packagist.org/packages/hideyukimori/nene-mcp) or [GitHub Releases](https://github.com/hideyukiMORI/nene-mcp/releases) for the latest tag. If a docs page shows a newer version than Packagist, use the newest **published** tag until Packagist syncs.

## Development clone

```bash
git clone https://github.com/hideyukiMORI/nene-mcp.git
cd nene-mcp
composer install
composer test
```

## Day 0 — about-only smoke

Before `tools.json` exists, omit `NENE_MCP_TOOLS_JSON`. The MCP server starts with only the built-in read-only tool `nene_mcp_about`:

```bash
export NENE_MCP_API_BASE_URL=http://localhost:8080
printf '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}\n' | php vendor/bin/nene-mcp
```

## Next steps

- [Cursor / MCP client setup](/tutorial/cursor-setup)
- [Integrate with NeNe](/howto/integrate-nene)
- [Environment variables](/reference/environment-variables)
