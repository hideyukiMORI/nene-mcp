# Bearer-native bridge example

Im Gegensatz zu den [NeNe-Katalogmustern](/howto/neene-catalog-patterns) gilt: Wenn Ihre API **`Authorization: Bearer`** verwendet (keine Session-Cookies), kann nene-mcp **authentifizierte Lese- und Schreibzugriffe** mit einem statischen Token aus der env weiterleiten.

Diese Anleitung entspricht Field Trial 206 – eine Bridge in reinem PHP + Sidecar-HTTP-API (API in beliebiger Sprache; der MCP-Prozess benötigt PHP 8.2+).

## Pattern

```text
inventory-api/          # your API (Node, Go, PHP, …) — Bearer auth
bridge/
├── composer.json       # requires hideyukimori/nene-mcp
├── docs/mcp/tools.json
└── .cursor/mcp.json    # spawns vendor/bin/nene-mcp
```

## 1. Install bridge

```bash
mkdir inventory-bridge && cd inventory-bridge
composer require hideyukimori/nene-mcp:^0.1
```

Zum Sidecar-Modell siehe [Andere Plattformen](/howto/other-platforms).

## 2. Obtain a Bearer token (out of band)

Verwenden Sie zuerst **außerhalb** von MCP den üblichen Client-Credentials- oder Login-Flow Ihrer API (curl, CI-Secret, Admin-Oberfläche). Beispiel für die Form der Antwort:

```json
{ "token": "your-agent-token", "token_type": "Bearer" }
```

Legen Sie das Token in der env des MCP-Hosts ab – **niemals** in `tools.json` oder git:

```json
"env": {
  "NENE_MCP_API_BASE_URL": "http://127.0.0.1:9090",
  "NENE_MCP_TOOLS_JSON": "/ABS/PATH/docs/mcp/tools.json",
  "NENE_MCP_BEARER_TOKEN": "your-agent-token"
}
```

::: warning Token issuance tools marked `write`
Wenn Sie einen **Token-Endpunkt** mit `"safety": "write"` in den Katalog aufnehmen, verlangt nene-mcp dennoch `NENE_MCP_BEARER_TOKEN`, bevor eine HTTP-Anfrage gesendet wird (fail-closed). Setzen Sie bei öffentlichen Token-Routen einen **Platzhalter**-Bearer in der env, um die Fail-closed-Prüfung zu erfüllen, oder lassen Sie den Token-Austausch aus dem Katalog heraus.
:::

## 3. Catalog (inventory sample)

```json
{
  "tools": [
    {
      "name": "getHealth",
      "title": "Health",
      "description": "Public GET /health",
      "safety": "read",
      "source": {
        "type": "openapi",
        "operationId": "health",
        "method": "GET",
        "path": "/health"
      },
      "inputSchema": {
        "type": "object",
        "properties": {},
        "additionalProperties": false
      },
      "responseSchemaRef": null
    },
    {
      "name": "listInventoryItems",
      "title": "List inventory",
      "description": "Bearer-protected GET /api/inventory/items",
      "safety": "read",
      "source": {
        "type": "openapi",
        "operationId": "listItems",
        "method": "GET",
        "path": "/api/inventory/items"
      },
      "inputSchema": {
        "type": "object",
        "properties": {},
        "additionalProperties": false
      },
      "responseSchemaRef": null
    },
    {
      "name": "createInventoryItem",
      "title": "Create item",
      "description": "Bearer-protected POST /api/inventory/items",
      "safety": "write",
      "source": {
        "type": "openapi",
        "operationId": "createItem",
        "method": "POST",
        "path": "/api/inventory/items"
      },
      "inputSchema": {
        "type": "object",
        "properties": {
          "sku": { "type": "string" },
          "qty": { "type": "integer" }
        },
        "required": ["sku"],
        "additionalProperties": false
      },
      "responseSchemaRef": null
    }
  ]
}
```

## 4. Bearer on protected **read** tools

nene-mcp blockiert bei `safety: read` **nicht** (kein Fail-closed), Ihre API kann aber bei GET dennoch ein Bearer-Token verlangen.

| Symptom | Fix |
| --- | --- |
| `listInventoryItems` → HTTP **401**, `isError: true` | `NENE_MCP_BEARER_TOKEN` in der MCP-env setzen (ist die Variable gesetzt, wird das Token auch bei GET gesendet) |
| Write tools blocked before HTTP | Erwartetes Fail-closed – zuerst Bearer setzen |

Das ist das Gegenteil der NeNe-Session-Cookies: Ein Bearer in der env funktioniert über **zustandslose** MCP-Aufrufe hinweg.

## 5. Smoke

```bash
export NENE_MCP_API_BASE_URL=http://127.0.0.1:9090
export NENE_MCP_TOOLS_JSON=/ABS/PATH/docs/mcp/tools.json
export NENE_MCP_BEARER_TOKEN=your-agent-token

printf '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"listInventoryItems","arguments":{}}}\n' \
  | php vendor/bin/nene-mcp
```

Erwartet: HTTP **200** und JSON-`items` im strukturierten Inhalt.

Write smoke:

```bash
printf '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"createInventoryItem","arguments":{"sku":"AGENT-1","qty":1}}}\n' \
  | php vendor/bin/nene-mcp
```

Erwartet: **201** (bzw. der Erfolgscode Ihrer API).

## 6. Team checklist — avoid partial catalog drift

Bevor Sie Agenten mitteilen, dass die Inventar-Tools verfügbar sind:

1. `tools/list` zeigt **jeden** erwarteten Tool-Namen (nicht nur `getHealth`).
2. Führen Sie den [Katalog-Smoke-Test](/howto/catalog-smoke-test) für **jedes** Read- und Schreib-Tool aus.
3. Committen Sie `tools.json` unter demselben Pfad, der in `.cursor/mcp.json` konfiguriert ist.

Ein JSON nur mit Health-Tool auszuliefern, obwohl die Dokumentation Inventar-Tools verspricht, ist ein Betreiberfehler – MCP kann fehlende Tools nicht erschließen.

## Related

- [Write tools & Bearer](/howto/write-tools-bearer)
- [NeNe catalog patterns](/howto/neene-catalog-patterns) — cookie-auth hosts
- [Other platforms](/howto/other-platforms)
