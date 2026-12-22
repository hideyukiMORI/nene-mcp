# Security model

nene-mcp assumes it is used as a **local-dev MCP bridge** to a trusted base URL. The threat model focuses on misconfiguration and catalog mistakes.

For **commercial adoption boundaries** (developer tool vs production gateway), see [Commercial use & production scope](/explanation/commercial-use-and-scope).

## Defaults

| Control | Behavior |
| --- | --- |
| Write tools | Fail closed without `NENE_MCP_BEARER_TOKEN` |
| HTTP redirects | Disabled (`follow_location = 0`) — prevents SSRF to internal hosts via redirects |
| Duplicate tool names | Rejected at catalog load (v0.1.3+) |
| Invalid `safety` value | Rejected at catalog load — must be `read` or `write` (v0.1.7+) |
| Secrets | Bearer only in env; never in catalog or `nene_mcp_about` |
| Stderr HTTP log | Opt-in (`NENE_MCP_LOG=stderr`); method/path/status/duration only — no Bearer or bodies |
| JSON-RPC errors | Safe messages; no stack traces on stdout |

## SSRF considerations

- Catalog paths are appended to the configured base URL
- Absolute URLs in catalog paths produce malformed requests against the base host — not fetches from arbitrary hosts
- Redirect following was disabled after a finding in Field Trial 3 (FT3)

## Operator responsibilities

- Keep Bearer tokens out of git and catalog JSON
- Pin the package version for production-like trials
- Review `safety: write` entries before sharing MCP config
- `nene_mcp_about` may include `catalogPath` (filesystem path to `tools.json`) for operator debugging — not a secret, but omit the catalog path from shared MCP configs if path disclosure matters
- Align `safety` with HTTP method + OpenAPI auth — do not label a Bearer-protected POST as `read` ([write-tools-bearer](/howto/write-tools-bearer#safety-label-vs-http-method))

## Reporting

See `SECURITY.md` in the repository; implementers should also read the [security policy](https://github.com/hideyukiMORI/nene-mcp/blob/main/docs/development/security-policy.md).

Every third field trial includes a security review (`N % 3 == 0`, where `N` is the FT number).

## Related

- [Write tools & Bearer](/howto/write-tools-bearer)
- [Field trials](/contributing/field-trials)
