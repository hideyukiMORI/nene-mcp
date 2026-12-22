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
| `StdioMcpServer` | JSON-RPC-Schleife: initialize, tools/list, tools/call |
| `MergedCatalog` | Eingebaute Tools + optionaler JSON-Katalog |
| `JsonToolCatalog` | Lädt und validiert `tools.json` |
| `NativeMcpHttpClient` | HTTP zur Basis-URL; Bearer aus der env; folgt keinen Redirects |

## Tool execution flow

1. Der MCP-Host sendet `tools/call` mit Tool-Name + Argumenten
2. Der Server ermittelt das Tool aus dem Katalog
3. **Schreib**-Tools prüfen `hasAuthentication()` – ohne Bearer-Token schlagen sie fehl
4. HTTP-Methode und -Pfad aus `source` im Katalog; Pfadparameter werden eingesetzt
5. Die Antwort wird als strukturierter MCP-Inhalt verpackt (`statusCode`, `body`, …)

## Configuration

Die gesamte Laufzeitkonfiguration erfolgt über **Umgebungsvariablen** – das Paket enthält keine Konfigurationsdateien.

Siehe [Umgebungsvariablen](/reference/environment-variables).
