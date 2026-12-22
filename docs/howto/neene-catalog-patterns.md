# NeNe catalog patterns

This page describes NeNe-specific conventions for mapping `docs/api/openapi.yaml` to `docs/mcp/tools.json`. nene-mcp has no NeNe code — these patterns come from the sample NeNe REST API.

## Path parameters (`id_{param}`)

NeNe often uses **key-value path segments**, not bare OpenAPI `{param}` segments.

| OpenAPI path | Catalog `path` | `tools/call` arguments |
| --- | --- | --- |
| `/todo/item/id_{id}` | `/todo/item/id_{id}` | `{ "id": "42" }` → HTTP `/todo/item/id_42` |

nene-mcp replaces each `{name}` token in `path` with the argument value (URL-encoded).

**Common mistake:** writing `/todo/item/{id}` in the generic OpenAPI style → NeNe returns **405** because the route expects `id_{id}`.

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

See also [Tool catalog JSON — path parameters](/reference/catalog-format).

## Base URL and `URI_ROOT`

`NENE_MCP_API_BASE_URL` is the **origin + optional deployment prefix** where NeNe serves HTTP. Catalog `path` values are appended to it.

| NeNe deployment | `NENE_MCP_API_BASE_URL` | Catalog path |
| --- | --- | --- |
| Root (`http://localhost:8080/health/index`) | `http://localhost:8080` | `/health/index` |
| Subdirectory `URI_ROOT=/mybiz/` | `http://localhost:8080/mybiz` | `/health/index` |

**Mismatch symptom:** HTTP **404** on health or business tools with `isError: true` — check the NeNe `URI_ROOT` and the reverse-proxy path prefix (see the [NeNe deployment docs](https://github.com/hideyukiMORI/NeNe)).

Do **not** put the prefix only in catalog paths while the base URL is the host root, unless that matches how NeNe actually routes.

## Session cookie auth (sample TODO module)

NeNe OpenAPI declares **`sessionCookie`** on `/todo/*` and on calls that follow `/session/login` — not Bearer.

nene-mcp today:

- Sends **`Authorization: Bearer …`** when `NENE_MCP_BEARER_TOKEN` is set
- Does **not** store `Set-Cookie` between MCP `tools/call` requests (stateless HTTP)

So a flow built from the docs alone (**login → listTodos → createTodo**) on the **stock NeNe sample** will not work end-to-end via MCP alone: `sessionLogin` may return 200, but the next call has no session cookie.

| Goal | Practical approach |
| --- | --- |
| Health / public reads | Works with MCP as documented |
| NeNe TODO module over MCP | Add Bearer-compatible auth in NeNe, or use a host/API designed for Bearer tokens |
| Custom bridge | Out of scope for nene-mcp unless an ADR adds optional cookie storage |

This is a **host auth model** limitation, not a catalog JSON bug.

## CSRF on NeNe writes (`X-CSRF-Token`)

NeNe TODO **POST/PUT/DELETE** routes declare **`csrfToken`** security in OpenAPI. After login, the API returns `Data.csrfToken` and expects this header:

```http
X-CSRF-Token: <token from login>
```

on mutating requests, together with the session cookie.

**Observed (FT215):** `POST /todo/index` with a session cookie but **without** `X-CSRF-Token` → `CSRF-TOKEN-INVALID`. With the header, the request succeeds.

nene-mcp today:

- Sends **only** `Authorization: Bearer …` (optional) and `Content-Type` — **no** `X-CSRF-Token` header support
- Does **not** map login response fields into follow-up HTTP headers
- Catalog JSON has no field for per-request headers

So even if session cookies were persisted, **NeNe write tools over MCP would still fail the CSRF check** unless the host adds Bearer-only writes or nene-mcp gains header/cookie plumbing (out of scope unless an ADR adds it).

| Step | NeNe browser app | nene-mcp |
| --- | --- | --- |
| Login | Sets cookie + stores CSRF token | `sessionLogin` may return `csrfToken`, but only in the tool response body |
| Create todo | Cookie + `X-CSRF-Token` | No cookie jar, no CSRF header → **fail** |

See [NeNe #380](https://github.com/hideyukiMORI/NeNe/issues/380) for optional Bearer auth aimed at agents.

## Write tools and login bootstrap

Tools with `"safety": "write"` require `NENE_MCP_BEARER_TOKEN` in the MCP process env; without it, they are blocked **before any HTTP request is sent** (fail-closed).

NeNe `/session/login` accepts unauthenticated POST, but nene-mcp still blocks the catalog login tool when no Bearer token is set in env. On hosts where login is public and the login endpoint ignores Bearer tokens, operators may set a **placeholder** token to satisfy the fail-closed check.

**Credentials in MCP arguments:** `user_id` / `user_pass` in `tools/call` appear in agent transcripts and host logs. Prefer env-based test accounts in dev; never commit secrets.

## Related

- [Integrate with NeNe](/howto/integrate-nene)
- [Write tools & Bearer](/howto/write-tools-bearer)
- [NeNe health catalog example](/howto/health-catalog-example)
