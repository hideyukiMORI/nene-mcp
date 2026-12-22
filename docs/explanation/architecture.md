# Architecture

```text
┌─────────────────┐     stdio JSON-RPC      ┌──────────────────┐
│  MCP client     │ ◄──────────────────────► │  bin/nene-mcp    │
│  (Cursor, etc.) │                         │  (PHP process)   │
└─────────────────┘                         └────────┬─────────┘
                                                     │ HTTP
                                                     ▼
                                            ┌──────────────────┐
                                            │  Your app        │
                                            │  (NeNe / other)  │
                                            └──────────────────┘
```

## Components

| Piece | Role |
| --- | --- |
| `StdioMcpServer` | JSON-RPC loop: initialize, tools/list, tools/call |
| `MergedCatalog` | Built-in tools + optional JSON catalog |
| `JsonToolCatalog` | Loads and validates `tools.json` |
| `NativeMcpHttpClient` | Sends HTTP requests to the base URL; reads the Bearer token from env; does not follow redirects |

## Tool execution flow

1. MCP host sends `tools/call` with tool name + arguments
2. Server resolves tool from catalog
3. For **write** tools, the server checks `hasAuthentication()` and fails the call if there is no Bearer token
4. Server takes the HTTP method and path from the catalog `source`, interpolates path params, and sends the request
5. Server wraps the response as MCP structured content (`statusCode`, `body`, …)

## Configuration

All runtime configuration comes from **environment variables** — the package has no config files.

See [Environment variables](/reference/environment-variables).
