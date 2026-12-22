# Cursor / MCP-Client einrichten

Der MCP-Host startet `vendor/bin/nene-mcp` per stdio mit Umgebungsvariablen. **Absolute Pfade** verwenden.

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

::: tip Relative Pfade — cwd-Falle
Relative Pfade können funktionieren, wenn das cwd des MCP-Prozesses das Projektroot ist. Andernfalls wird der Katalog nicht gefunden. Verwenden Sie in `.cursor/mcp.json` **absolute Pfade**.
:::

## Schreib-Tools

Bearer nur im MCP-`env`-Block. Siehe [Schreib-Tools & Bearer](/de/howto/write-tools-bearer).

## Prüfen

1. Der MCP-Server startet ohne Stacktraces auf stderr
2. `tools/list` → `nene_mcp_about` (+ Katalog-Tools)
3. `tools/call` auf ein Read-Tool → HTTP-Status + JSON-Body

## Weiter

- [NeNe integrieren](/de/howto/integrate-nene)
- [Bearer-native Bridge](/de/howto/bearer-native-bridge-example)
