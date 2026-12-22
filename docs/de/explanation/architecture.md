# Architektur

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

## Komponenten

| Komponente | Aufgabe |
| --- | --- |
| `StdioMcpServer` | JSON-RPC-Schleife: initialize, tools/list, tools/call |
| `MergedCatalog` | Eingebaute Tools + optionaler JSON-Katalog |
| `JsonToolCatalog` | Lädt und validiert `tools.json` |
| `NativeMcpHttpClient` | Sendet HTTP-Anfragen an die Basis-URL; liest das Bearer-Token aus der env; folgt keinen Redirects |

## Ablauf einer Tool-Ausführung

1. Der MCP-Host sendet `tools/call` mit Tool-Name + Argumenten
2. Der Server ermittelt das Tool aus dem Katalog
3. Bei **Schreib**-Tools prüft der Server `hasAuthentication()` und lässt den Aufruf ohne Bearer-Token fehlschlagen
4. Der Server übernimmt HTTP-Methode und -Pfad aus `source` im Katalog, setzt die Pfadparameter ein und sendet die Anfrage
5. Der Server verpackt die Antwort als strukturierten MCP-Inhalt (`statusCode`, `body`, …)

## Konfiguration

Die gesamte Laufzeitkonfiguration erfolgt über **Umgebungsvariablen** – das Paket enthält keine Konfigurationsdateien.

Siehe [Umgebungsvariablen](/reference/environment-variables).
