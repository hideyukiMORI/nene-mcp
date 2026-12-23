# Tool-Katalog-JSON

Format für committete Kataloge, kompatibel mit `docs/mcp/tools.json` von NENE2.

## Struktur der obersten Ebene

```json
{
  "tools": [
    {
      "name": "getHealthCheck",
      "title": "Health check",
      "description": "GET /health/index",
      "safety": "read",
      "source": {
        "type": "openapi",
        "operationId": "healthCheck",
        "method": "GET",
        "path": "/health/index"
      },
      "inputSchema": {
        "type": "object",
        "properties": {},
        "additionalProperties": false
      },
      "responseSchemaRef": null
    }
  ]
}
```

## Regeln

| Feld | Regel |
| --- | --- |
| `name` | Im gesamten Katalog eindeutig (wird seit v0.1.3 erzwungen) |
| `safety` | **Nur `read` oder `write`** (wird beim Laden des Katalogs geprüft; `write` erfordert ein Bearer-Token in der env, **bevor eine HTTP-Anfrage gesendet wird**) |
| `source.type` | Muss in JSON-Katalogen `openapi` sein |
| `source.path` | Relativer Pfad bevorzugt; wird an die Basis-URL angehängt |
| `source.operationId` | Sollte zur Nachvollziehbarkeit mit der `operationId` in OpenAPI übereinstimmen |
| `inputSchema` | JSON-Schema-Objekt für MCP-Clients |

## Pfadparameter

Verwenden Sie `{param}` in `path` und übergeben Sie die Werte in den `tools/call`-Argumenten. nene-mcp fügt jeden Wert URL-kodiert ein.

**NeNe-Konvention:** Übernehmen Sie Pfade wie `/todo/item/id_{id}` unverändert aus OpenAPI und ändern Sie sie nicht in `/todo/item/{id}`. Siehe [NeNe-Katalogmuster](/de/howto/neene-catalog-patterns).

## Query-Parameter (GET)

Bei `GET`-Tools werden Argumente, die **nicht** als `{param}`-Token **verbraucht** werden, als **Query-String** angehängt (`http_build_query`).

Beispiel für einen Katalogeintrag:

```json
{
  "name": "searchInventory",
  "safety": "read",
  "source": {
    "type": "openapi",
    "operationId": "searchItems",
    "method": "GET",
    "path": "/api/inventory/items"
  },
  "inputSchema": {
    "type": "object",
    "properties": { "sku": { "type": "string" } },
    "additionalProperties": false
  }
}
```

`tools/call` mit `{ "sku": "WIDGET-1" }` → `GET /api/inventory/items?sku=WIDGET-1`.

Bei POST-, PUT- und PATCH-Tools werden die übrigen Argumente zum JSON-Body (nicht zum Query-String).

## Safety und HTTP-Methode

`safety` steuert die **Fail-closed-Prüfung von nene-mcp**; das Feld ist unabhängig von der OpenAPI-Security.

| `source.method` | OpenAPI-Authentifizierung | Empfohlenes `safety` |
| --- | --- | --- |
| GET | öffentlich | `read` |
| GET | Bearer erforderlich | `read` + `NENE_MCP_BEARER_TOKEN` in der MCP-env setzen |
| POST / PUT / PATCH / DELETE | Bearer erforderlich | **`write`** (fail-closed ohne Bearer in der env) |

Kennzeichnen Sie ein Bearer-geschütztes **POST** **nicht** als `"safety": "read"` in der Erwartung, dass es fail-closed blockiert wird – nene-mcp sendet die Anfrage ohne Bearer-Token, wenn keines gesetzt ist, und die API antwortet mit 401. Siehe [Schreib-Tools & Bearer – Safety-Label vs. HTTP-Methode](/de/howto/write-tools-bearer#safety-label-vs-http-method).

## Validierungsfehler

Ungültiges JSON, doppelte Namen oder fehlende Pflichtfelder führen bei `tools/list` zu einem sicheren JSON-RPC-Fehler.

## Beispiel

Vollständiges NeNe-Health-Beispiel: [NeNe-Health-Katalog](/de/howto/health-catalog-example).
