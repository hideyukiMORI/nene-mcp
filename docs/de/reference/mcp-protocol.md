# MCP protocol surface

nene-mcp implementiert eine **Teilmenge** von MCP über zeilenweise getrenntes JSON-RPC auf stdio.

## Supported methods

| Method | Description |
| --- | --- |
| `initialize` | Gibt Serverinformationen und Capabilities zurück |
| `tools/list` | Eingebaute Tools + Katalog-Tools |
| `tools/call` | Tool ausführen (eingebaut oder HTTP-basiert) |
| `notifications/initialized` | Wird ohne Antwort zur Kenntnis genommen |

Nicht unterstützte Methoden liefern den JSON-RPC-Fehler `-32601`.

## Built-in tool

| Name | Safety | Description |
| --- | --- | --- |
| `nene_mcp_about` | read | Paketversion, PHP-Version, aufgelöste Pfade (keine Secrets) |

## Tool list shape

Jedes Tool enthält:

- `name`, `title`, `description`
- `inputSchema` (JSON Schema)
- `annotations.readOnlyHint` — `true`, wenn `safety: read`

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

## Protocol version

`initialize` meldet `protocolVersion: 2024-11-05`.
