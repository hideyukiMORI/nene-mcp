# Umgebungsvariablen

| Variable | Erforderlich | Beschreibung |
| --- | --- | --- |
| `NENE_MCP_API_BASE_URL` | Ja | REST-Basis-URL (z. B. `http://localhost:8080`) |
| `NENE_MCP_TOOLS_JSON` | Nein | Absoluter Pfad zur JSON-Datei des Tool-Katalogs |
| `NENE_MCP_BEARER_TOKEN` | Für Schreib-Tools | Bearer-Token für geschützte Endpunkte |

## Betrieb in KMU / Staging (optional)

| Variable | Standard | Beschreibung |
| --- | --- | --- |
| `NENE_MCP_HTTP_TIMEOUT_SEC` | `10` | HTTP-Stream-Timeout in Sekunden (`1`–`120`; bei ungültigen Werten gilt `10`) |
| `NENE_MCP_TLS_CA_FILE` | nicht gesetzt | Absoluter Pfad zum PEM-CA-Bundle für `https://`-Basis-URLs (interne/Staging-CAs) |
| `NENE_MCP_LOG` | nicht gesetzt | Auf `stderr` setzen, um pro HTTP-Aufruf eine sichere Zeile auf **stderr** zu protokollieren (Methode, Pfad, Status, Dauer – niemals Bearer oder Bodys) |

Siehe [Einführungs-Checkliste für KMU](/explanation/smb-adoption-checklist).

## NENE2-Aliase

Aus Kompatibilitätsgründen akzeptiert:

| nene-mcp | Alias |
| --- | --- |
| `NENE_MCP_API_BASE_URL` | `NENE2_LOCAL_API_BASE_URL` |
| `NENE_MCP_TOOLS_JSON` | `NENE2_LOCAL_TOOLS_JSON` |

## Hinweise zum Verhalten

- Ohne `NENE_MCP_TOOLS_JSON` → nur `nene_mcp_about` wird aufgelistet
- Ungültiger Katalogpfad → `tools/list` schlägt mit einem JSON-RPC-Fehler fehl
- Das Bearer-Token erscheint nie in Tool-Antworten oder in Logs
- `NENE_MCP_LOG=stderr` schreibt nie auf stdout (die JSON-RPC-Verbindung bleibt sauber)

## Beispiel (Cursor)

```json
"env": {
  "NENE_MCP_API_BASE_URL": "http://localhost:8080",
  "NENE_MCP_TOOLS_JSON": "/ABS/PATH/docs/mcp/tools.json",
  "NENE_MCP_HTTP_TIMEOUT_SEC": "30",
  "NENE_MCP_LOG": "stderr"
}
```

## Beispiel (Staging-HTTPS + private CA)

```json
"env": {
  "NENE_MCP_API_BASE_URL": "https://staging-api.example.internal",
  "NENE_MCP_TOOLS_JSON": "/ABS/PATH/docs/mcp/tools.json",
  "NENE_MCP_BEARER_TOKEN": "from-secret-store",
  "NENE_MCP_TLS_CA_FILE": "/etc/ssl/certs/internal-ca.pem",
  "NENE_MCP_HTTP_TIMEOUT_SEC": "45",
  "NENE_MCP_LOG": "stderr"
}
```
