# Environment variables

| Variable | Erforderlich | Beschreibung |
| --- | --- | --- |
| `NENE_MCP_API_BASE_URL` | Ja | REST-Basis-URL (z. B. `http://localhost:8080`) |
| `NENE_MCP_TOOLS_JSON` | Nein | Absoluter Pfad zur JSON-Datei des Tool-Katalogs |
| `NENE_MCP_BEARER_TOKEN` | Für Schreib-Tools | Bearer-Token für geschützte Endpunkte |

## NENE2 aliases

Aus Kompatibilitätsgründen akzeptiert:

| nene-mcp | Alias |
| --- | --- |
| `NENE_MCP_API_BASE_URL` | `NENE2_LOCAL_API_BASE_URL` |
| `NENE_MCP_TOOLS_JSON` | `NENE2_LOCAL_TOOLS_JSON` |

## Behavior notes

- Ohne `NENE_MCP_TOOLS_JSON` → nur `nene_mcp_about` wird aufgelistet
- Ungültiger Katalogpfad → `tools/list` schlägt mit einem JSON-RPC-Fehler fehl
- Das Bearer-Token erscheint nie in Tool-Antworten oder in Logs

## Example (Cursor)

```json
"env": {
  "NENE_MCP_API_BASE_URL": "http://localhost:8080",
  "NENE_MCP_TOOLS_JSON": "/ABS/PATH/docs/mcp/tools.json"
}
```
