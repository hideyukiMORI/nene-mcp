# Exemple de catalogue health pour NeNe

Copiez ce catalogue dans `docs/mcp/tools.json` de votre application NeNe. Il est aligné sur le fichier `docs/api/openapi.yaml` de NeNe (`operationId: healthCheck`).

```json
{
  "tools": [
    {
      "name": "getHealthCheck",
      "title": "Health Check",
      "description": "GET /health/index (operationId healthCheck).",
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

## Déploiement dans un sous-répertoire (`URI_ROOT`)

Lorsque NeNe est servi sous un préfixe de chemin, incluez ce préfixe dans **`NENE_MCP_API_BASE_URL`** (ex. `http://localhost:8080/mybiz`). Les chemins du catalogue restent relatifs à la route (`/health/index`). Voir [Patterns de catalogue NeNe](/fr/howto/neene-catalog-patterns).

## Vérifier

```bash
export NENE_MCP_API_BASE_URL=http://localhost:8080
export NENE_MCP_TOOLS_JSON=/ABS/PATH/docs/mcp/tools.json
printf '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"getHealthCheck","arguments":{}}}\n' \
  | php vendor/bin/nene-mcp
```

Attendu : `statusCode` 200 dans le contenu structuré.

## Voir aussi

- [JSON du catalogue](/fr/reference/catalog-format)
- [Intégrer nene-mcp à NeNe](/fr/howto/integrate-nene)
