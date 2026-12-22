# Katalog-Smoke-Test

Prüfen Sie die MCP-Anbindung, bevor Sie Schreib-Tools freigeben.

## 1. Nur about

```bash
unset NENE_MCP_TOOLS_JSON
export NENE_MCP_API_BASE_URL=http://localhost:8080
printf '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}\n' | php vendor/bin/nene-mcp
```

Erwartet: genau ein Tool, `nene_mcp_about`.

## 2. Mit Katalog

Rufen Sie mit `tools/call` ein Lese-Tool auf. Erwartet: `statusCode` und ein JSON-`body` im strukturierten Inhalt.

## 2b. Tool-Anzahl (partieller Katalog)

Prüfen Sie nach `tools/list`, ob **alle** erwarteten Fach-Tools aufgeführt sind – nicht nur das Health-Tool. Fehlen Tools, können Agenten sie nicht aufrufen; korrigieren Sie dann `tools.json` und stellen Sie die MCP-Konfiguration erneut bereit, bevor Sie MCP als einsatzbereit ankündigen. Siehe [Beispiel für eine Bearer-native Bridge](/de/howto/bearer-native-bridge-example).

## Häufige Fehler

| Symptom | Ursache |
| --- | --- |
| HTTP 401 bei einem Lese-Tool | Bearer-geschütztes GET – `NENE_MCP_BEARER_TOKEN` setzen |
| Agent meldet „Tool fehlt“ | Unvollständiger Katalog bereitgestellt – Tool-Liste prüfen (§2b) |
| Fehler wegen eines doppelten Namens | Zwei Tools mit gleichem `name` |
