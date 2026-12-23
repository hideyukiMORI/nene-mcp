# Cursor / MCP-Client einrichten

Konfigurieren Sie Ihren MCP-Host so, dass er `vendor/bin/nene-mcp` über stdio startet und die Umgebungsvariablen übergibt.

## Mit Katalog

Verwenden Sie für die `php`-Argumente und `NENE_MCP_TOOLS_JSON` **absolute Pfade**:

```json
{
  "mcpServers": {
    "nene-mcp": {
      "command": "php",
      "args": ["/ABS/PATH/vendor/bin/nene-mcp"],
      "env": {
        "NENE_MCP_API_BASE_URL": "http://localhost:8080",
        "NENE_MCP_TOOLS_JSON": "/ABS/PATH/your-app/docs/mcp/tools.json"
      }
    }
  }
}
```

## Smoke-Test ohne Katalog

Lassen Sie `NENE_MCP_TOOLS_JSON` weg, bis die Katalogdatei existiert:

```json
{
  "mcpServers": {
    "nene-mcp": {
      "command": "php",
      "args": ["/ABS/PATH/vendor/bin/nene-mcp"],
      "env": {
        "NENE_MCP_API_BASE_URL": "http://localhost:8080"
      }
    }
  }
}
```

Setzen Sie `NENE_MCP_TOOLS_JSON` **nicht** auf einen Platzhalterpfad – bei einer fehlenden Datei schlägt `tools/list` vollständig fehl.

::: tip Relative Pfade funktionieren manchmal – vermeiden Sie sie trotzdem
Wenn der MCP-Host mit dem Stammverzeichnis Ihres Projekts als Arbeitsverzeichnis startet, wird `docs/mcp/tools.json` möglicherweise gefunden – aber **nur auf Ihrem Rechner**. Bei Teammitgliedern, die einen Unterordner oder ein Monorepo-Paket öffnen, und bei CI-Agenten mit anderem Arbeitsverzeichnis wird der **Katalog nicht gefunden**, ohne dass ein HTTP-Fehler erscheint. Verwenden Sie in committeten `.cursor/mcp.json`-Vorlagen **absolute Pfade** oder dokumentieren Sie, wie alle Entwickelnden ihren eigenen Pfad einsetzen.
:::

## Schreib-Tools

Wenn der Katalog Einträge mit `"safety": "write"` enthält, tragen Sie das Bearer-Token nur im `env`-Block des MCP-Hosts ein – niemals in git:

```json
"env": {
  "NENE_MCP_API_BASE_URL": "http://localhost:8080",
  "NENE_MCP_TOOLS_JSON": "/ABS/PATH/docs/mcp/tools.json",
  "NENE_MCP_BEARER_TOKEN": "your-session-token"
}
```

Siehe [Schreib-Tools & Bearer](/de/howto/write-tools-bearer).

## Prüfen

1. Der MCP-Server startet ohne Stack-Traces auf stderr
2. `tools/list` → `nene_mcp_about` (+ Katalog-Tools, sofern konfiguriert)
3. `tools/call` auf ein Lese-Tool → HTTP-Status + JSON-Body
