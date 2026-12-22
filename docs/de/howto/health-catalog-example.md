# NeNe Health-Katalog Beispiel

Kopieren Sie dies in Ihrer NeNe-App nach `docs/mcp/tools.json`. Der Katalog ist auf `docs/api/openapi.yaml` von NeNe abgestimmt (`operationId: healthCheck`).

```json
{
  "tools": [
    {
      "name": "getHealthCheck",
      "title": "Health Check",
      "description": "GET /health/index",
      "safety": "read",
      "source": {
        "type": "openapi",
        "operationId": "healthCheck",
        "method": "GET",
        "path": "/health/index"
      },
      "inputSchema": {
        "type": "object",
        "properties": {},
        "additionalProperties": false
      },
      "responseSchemaRef": null
    }
  ]
}
```

## URI_ROOT

Wenn NeNe unter einem Pfadpräfix läuft, muss `NENE_MCP_API_BASE_URL` dieses Präfix enthalten (z. B. `http://localhost:8080/mybiz`). Die Katalogpfade bleiben relativ zur Route (`/health/index`). Details: [NeNe-Katalogmuster](/de/howto/neene-catalog-patterns).

## Weiter

- [Katalog-JSON](/de/reference/catalog-format)
- [NeNe integrieren](/de/howto/integrate-nene)
