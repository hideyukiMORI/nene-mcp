# Beispiel für eine Bearer-native Bridge

Wenn Ihre API **`Authorization: Bearer`** statt Session-Cookies verwendet, kann nene-mcp **authentifizierte Lese- und Schreibzugriffe** mit einem statischen Token aus der env weiterleiten. Informationen zu Cookie-basierten Hosts finden Sie unter [NeNe-Katalogmuster](/howto/neene-catalog-patterns).

Diese Anleitung entspricht Feldversuch 206 – einer Bridge in reinem PHP, die als Sidecar neben einer HTTP-API läuft (die API kann in einer beliebigen Sprache geschrieben sein; der MCP-Prozess benötigt PHP 8.2+).

## Muster

```text
inventory-api/          # your API (Node, Go, PHP, …) — Bearer auth
bridge/
├── composer.json       # requires hideyukimori/nene-mcp
├── docs/mcp/tools.json
└── .cursor/mcp.json    # spawns vendor/bin/nene-mcp
```

## 1. Bridge installieren

```bash
mkdir inventory-bridge && cd inventory-bridge
composer require hideyukimori/nene-mcp:^0.1
```

Zum Sidecar-Modell siehe [Andere Plattformen](/howto/other-platforms).

## 2. Bearer-Token beschaffen (außerhalb von MCP)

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

::: warning Als `write` gekennzeichnete Tools zur Token-Ausgabe
Wenn Sie einen **Token-Endpunkt** mit `"safety": "write"` in den Katalog aufnehmen, verlangt nene-mcp dennoch `NENE_MCP_BEARER_TOKEN`, bevor eine HTTP-Anfrage gesendet wird (fail-closed). Setzen Sie bei öffentlichen Token-Routen einen **Platzhalter**-Bearer in der env, um die Fail-closed-Prüfung zu erfüllen, oder halten Sie den Token-Austausch aus dem Katalog heraus.
:::

## 3. Katalog (Inventarbeispiel)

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

## 4. Bearer bei geschützten **Lese**-Tools

nene-mcp blockiert bei `safety: read` **nicht** (kein Fail-closed), Ihre API kann aber bei GET dennoch ein Bearer-Token verlangen.

| Symptom | Lösung |
| --- | --- |
| `listInventoryItems` → HTTP **401**, `isError: true` | `NENE_MCP_BEARER_TOKEN` in der MCP-env setzen (ist die Variable gesetzt, wird das Token auch bei GET gesendet) |
| Schreib-Tools werden vor der HTTP-Anfrage blockiert | Erwartetes Fail-closed – zuerst Bearer setzen |

Anders als die Session-Cookies von NeNe funktioniert ein Bearer-Token in der env über **zustandslose** MCP-Aufrufe hinweg.

## 5. Smoke-Test

```bash
export NENE_MCP_API_BASE_URL=http://127.0.0.1:9090
export NENE_MCP_TOOLS_JSON=/ABS/PATH/docs/mcp/tools.json
export NENE_MCP_BEARER_TOKEN=your-agent-token

printf '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"listInventoryItems","arguments":{}}}\n' \
  | php vendor/bin/nene-mcp
```

Erwartet: HTTP **200** und ein JSON-Body mit `items` im strukturierten Inhalt.

Smoke-Test für Schreibzugriffe:

```bash
printf '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"createInventoryItem","arguments":{"sku":"AGENT-1","qty":1}}}\n' \
  | php vendor/bin/nene-mcp
```

Erwartet: **201** (bzw. der Erfolgscode Ihrer API).

## 6. Team-Checkliste – unvollständige Kataloge vermeiden

Bevor Sie Agenten mitteilen, dass die Inventar-Tools verfügbar sind:

1. `tools/list` zeigt **jeden** erwarteten Tool-Namen (nicht nur `getHealth`).
2. Führen Sie den [Katalog-Smoke-Test](/howto/catalog-smoke-test) für **jedes** Lese- und Schreib-Tool aus.
3. Committen Sie `tools.json` unter demselben Pfad, der in `.cursor/mcp.json` konfiguriert ist.
4. Verändernde Tools, die Bearer erfordern, verwenden `"safety": "write"` – nicht `read` ([Safety-Label vs. HTTP-Methode](/howto/write-tools-bearer#safety-label-vs-http-method)).

Einen Katalog bereitzustellen, der nur das Health-Tool enthält, obwohl die Dokumentation Inventar-Tools verspricht, ist ein Betreiberfehler – MCP kann fehlende Tools nicht erschließen.

## Verwandte Themen

- [Schreib-Tools & Bearer](/howto/write-tools-bearer)
- [NeNe-Katalogmuster](/howto/neene-catalog-patterns) – Hosts mit Cookie-Authentifizierung
- [Andere Plattformen](/howto/other-platforms)
