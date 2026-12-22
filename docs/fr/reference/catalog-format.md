# Tool catalog JSON

Format de catalogue versionné, compatible avec le `docs/mcp/tools.json` de NENE2.

## Top-level shape

```json
{
  "tools": [
    {
      "name": "getHealthCheck",
      "title": "Health check",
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

## Rules

| Field | Rule |
| --- | --- |
| `name` | Unique dans tout le catalogue (imposé à partir de la v0.1.3) |
| `safety` | `read` ou `write` (toute valeur autre que « read » exige un Bearer) |
| `source.type` | Doit valoir `openapi` dans les catalogues JSON |
| `source.path` | Chemin relatif de préférence ; ajouté à l'URL de base |
| `inputSchema` | Objet JSON Schema destiné aux clients MCP |

## Path parameters

Utilisez `{param}` dans `path` ; fournissez les valeurs dans les arguments de `tools/call`.

**NeNe :** chemins comme `/todo/item/id_{id}` — copiez le chemin OpenAPI tel quel, et non `/todo/item/{id}`. Voir [Motifs catalogue NeNe](/fr/howto/neene-catalog-patterns).

## Paramètres de requête (GET)

Pour les outils **GET**, les arguments non utilisés dans `{path}` deviennent une **query string** (`?sku=…`). Voir [Tool catalog JSON (en)](/reference/catalog-format).

## Validation errors

Un JSON invalide, des noms en double ou des champs obligatoires manquants font échouer `tools/list` avec une erreur JSON-RPC sûre.

## Sample

Exemple complet : [Exemple catalogue health NeNe](/fr/howto/health-catalog-example).
