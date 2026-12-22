# MCP protocol surface

nene-mcp implementiert eine **Teilmenge** von MCP über JSON-RPC mit Zeilenumbruch als Trennzeichen auf stdio.

## Supported methods

| Methode | Beschreibung |
| --- | --- |
| `initialize` | Gibt Serverinformationen und Capabilities zurück |
| `tools/list` | Listet eingebaute Tools und Katalog-Tools auf |
| `tools/call` | Führt ein Tool aus (eingebaut oder HTTP-basiert) |
| `notifications/initialized` | Wird akzeptiert; es wird keine Antwort gesendet |

Nicht unterstützte Methoden liefern den JSON-RPC-Fehler `-32601`.

## Built-in tool

| Name | Safety | Beschreibung |
| --- | --- | --- |
| `nene_mcp_about` | read | Paketversion, PHP-Version, aufgelöste Pfade (keine Secrets) |

## Tool list shape

Jedes Tool enthält:

- `name`, `title`, `description`
- `inputSchema` (JSON Schema)
- `annotations.readOnlyHint` – `true`, wenn `safety: read`

## tools/call result

HTTP-basierte Tools geben strukturierten Inhalt zurück:

```json
{
  "statusCode": 200,
  "requestId": "...",
  "body": { }
}
```

Bei HTTP-Fehlern wird `isError: true` gesetzt; der strukturierte Inhalt wird trotzdem zurückgegeben.

## Transport- und Verbindungsfehler

Kann die TCP-/HTTP-Schicht eine Anfrage nicht abschließen (Verbindung abgelehnt, DNS-Fehler, Timeout), gibt `tools/call` einen JSON-RPC-**Fehler** (typischerweise `-32603`) mit einer kurzen Meldung zurück – kein `result`-Objekt mit `statusCode`. Das unterscheidet sich von HTTP-4xx/5xx-Antworten eines erreichbaren Hosts, die weiterhin strukturierten Inhalt mit `isError: true` liefern.

Prüfen Sie `NENE_MCP_API_BASE_URL` mit dem [Katalog-Smoke-Test](/howto/catalog-smoke-test), bevor Sie Schreib-Tools aktivieren.

## Protocol version

`initialize` meldet `protocolVersion: 2024-11-05`.
