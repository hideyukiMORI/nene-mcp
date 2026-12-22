# Cursor / MCP-Client einrichten

Konfigurieren Sie Ihren MCP-Host so, dass er `vendor/bin/nene-mcp` über stdio startet und die Umgebungsvariablen übergibt. Verwenden Sie für die `php`-Argumente und `NENE_MCP_TOOLS_JSON` **absolute Pfade**.

## Mit Katalog

```json
{
  "mcpServers": {
    "nene-mcp": {
      "command": "php",
      "args": ["/ABS/PFAD/vendor/bin/nene-mcp"],
      "env": {
        "NENE_MCP_API_BASE_URL": "http://localhost:8080",
        "NENE_MCP_TOOLS_JSON": "/ABS/PFAD/docs/mcp/tools.json"
      }
    }
  }
}
```

::: tip Relative Pfade funktionieren manchmal – vermeiden Sie sie trotzdem
Relative Pfade können funktionieren, wenn das Arbeitsverzeichnis des MCP-Prozesses das Stammverzeichnis des Projekts ist – aber nur auf Ihrem Rechner. Bei Teammitgliedern, die einen Unterordner öffnen, und bei CI-Agenten mit anderem Arbeitsverzeichnis wird der Katalog nicht gefunden, ohne dass ein HTTP-Fehler erscheint. Verwenden Sie in `.cursor/mcp.json` **absolute Pfade**.
:::

## Schreib-Tools

Wenn der Katalog Einträge mit `"safety": "write"` enthält, tragen Sie das Bearer-Token nur im `env`-Block des MCP-Hosts ein – niemals in git. Siehe [Schreib-Tools & Bearer](/de/howto/write-tools-bearer).

## Prüfen

1. Der MCP-Server startet ohne Stacktraces auf stderr
2. `tools/list` → `nene_mcp_about` (+ Katalog-Tools, sofern konfiguriert)
3. `tools/call` auf ein Lese-Tool → HTTP-Status + JSON-Body

## Weiter

- [NeNe integrieren](/de/howto/integrate-nene)
- [Beispiel für eine Bearer-native Bridge](/de/howto/bearer-native-bridge-example)
