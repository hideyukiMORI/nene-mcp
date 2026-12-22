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

```bash
export NENE_MCP_TOOLS_JSON=/ABS/PATH/docs/mcp/tools.json
printf '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"getHealthCheck","arguments":{}}}\n' \
  | php vendor/bin/nene-mcp
```

Erwartet: `statusCode` und ein JSON-`body` im strukturierten Inhalt.

## 2b. Tool-Anzahl (partieller Katalog)

Prüfen Sie nach `tools/list`, ob **alle** Fach-Tools aufgeführt sind, die Ihr Team erwartet – nicht nur das Health-Tool:

```bash
printf '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}\n' | php vendor/bin/nene-mcp \
  | php -r '$d=json_decode(stream_get_contents(STDIN),true); foreach($d["result"]["tools"] as $t){ if($t["name"]!=="nene_mcp_about") echo $t["name"],PHP_EOL; }'
```

Fehlen Bestands- oder Schreib-Tools in dieser Liste, können Agenten sie nicht aufrufen; korrigieren Sie dann `tools.json` und stellen Sie die MCP-Konfiguration erneut bereit, bevor Sie MCP als einsatzbereit ankündigen. Siehe [Beispiel für eine Bearer-native Bridge](/de/howto/bearer-native-bridge-example).

## 3. Automatisierungs-Harness

Im nene-mcp-Repository:

```bash
tools/ft-runner.sh smoke /path/to/tools.json
tools/ft-runner.sh write-failclosed /tmp/ft-write
```

## Häufige Fehler

| Symptom | Wahrscheinliche Ursache |
| --- | --- |
| `tools/list`-Fehler beim Start | Ungültiger Katalogpfad oder fehlende Katalogdatei |
| HTTP-Verbindung abgelehnt | App läuft nicht oder falsche Basis-URL |
| Fehler wegen eines doppelten Namens | Zwei Tools mit gleichem `name` (v0.1.3+) |
| HTTP 401 bei einem Lese-Tool | Bearer-geschütztes GET – `NENE_MCP_BEARER_TOKEN` setzen ([Bearer-natives Beispiel](/de/howto/bearer-native-bridge-example)) |
| HTTP 401 bei einem verändernden Tool, kein JSON-RPC-Bearer-Fehler | `safety: read` bei POST/PUT – `write` verwenden oder `NENE_MCP_BEARER_TOKEN` setzen ([Safety und Methode](/de/howto/write-tools-bearer#safety-label-vs-http-methode)) |
| Agent meldet „Tool fehlt“ | Unvollständiger Katalog bereitgestellt – Tool-Liste prüfen (§2b) |
