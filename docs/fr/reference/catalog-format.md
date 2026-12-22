# Tool catalog JSON

Format du catalogue commité dans le dépôt, compatible avec le `docs/mcp/tools.json` de NENE2.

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

| Champ | Règle |
| --- | --- |
| `name` | Unique dans tout le catalogue (imposé à partir de la v0.1.3) |
| `safety` | `read` ou `write` uniquement (contrôlé au chargement du catalogue ; la valeur « write » exige un jeton Bearer dans l'env avant toute requête HTTP) |
| `source.type` | Doit valoir `openapi` dans les catalogues JSON |
| `source.path` | Chemin relatif de préférence ; ajouté à l'URL de base |
| `inputSchema` | Objet JSON Schema destiné aux clients MCP |

## Path parameters

Utilisez `{param}` dans `path` ; fournissez les valeurs dans les arguments de `tools/call`. nene-mcp encode chaque valeur pour l'URL.

**NeNe :** pour les chemins comme `/todo/item/id_{id}`, copiez le chemin OpenAPI tel quel ; ne le remplacez pas par `/todo/item/{id}`. Voir [Modèles de catalogue NeNe](/fr/howto/neene-catalog-patterns).

## Paramètres de requête (GET)

Pour les outils **GET**, les arguments non utilisés dans `{path}` deviennent une **chaîne de requête** (`?sku=…`). Voir [Tool catalog JSON (en)](/reference/catalog-format).

## Validation errors

Un JSON invalide, des noms en double ou des champs obligatoires manquants font échouer `tools/list` avec une erreur JSON-RPC sans information sensible.

## Sample

Exemple complet : [Exemple catalogue health NeNe](/fr/howto/health-catalog-example).
