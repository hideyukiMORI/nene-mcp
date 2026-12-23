# JSON du catalogue d'outils

Format du catalogue committé dans le dépôt, compatible avec le `docs/mcp/tools.json` de NENE2.

## Structure de premier niveau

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

## Règles

| Champ | Règle |
| --- | --- |
| `name` | Unique dans tout le catalogue (imposé à partir de la v0.1.3) |
| `safety` | **`read` ou `write` uniquement** (contrôlé au chargement du catalogue ; `write` exige un token Bearer dans l'env **avant toute requête HTTP**) |
| `source.type` | Doit valoir `openapi` dans les catalogues JSON |
| `source.path` | Chemin relatif de préférence ; ajouté à l'URL de base |
| `source.operationId` | Doit correspondre à l'`operationId` OpenAPI pour la traçabilité |
| `inputSchema` | Objet JSON Schema destiné aux clients MCP |

## Paramètres de chemin

Utilisez `{param}` dans `path` ; fournissez les valeurs dans les arguments de `tools/call`. nene-mcp encode chaque valeur pour l'URL.

**Convention NeNe :** pour les chemins comme `/todo/item/id_{id}`, copiez le chemin OpenAPI tel quel ; ne le remplacez pas par `/todo/item/{id}`. Voir [Patterns de catalogue NeNe](/fr/howto/neene-catalog-patterns).

## Paramètres de requête (GET)

Pour les outils `GET`, les arguments **non consommés** par des tokens `{param}` sont ajoutés sous forme de **chaîne de requête** (`http_build_query`).

Exemple d'entrée de catalogue :

```json
{
  "name": "searchInventory",
  "safety": "read",
  "source": {
    "type": "openapi",
    "operationId": "searchItems",
    "method": "GET",
    "path": "/api/inventory/items"
  },
  "inputSchema": {
    "type": "object",
    "properties": { "sku": { "type": "string" } },
    "additionalProperties": false
  }
}
```

`tools/call` avec `{ "sku": "WIDGET-1" }` → `GET /api/inventory/items?sku=WIDGET-1`.

Pour les outils POST, PUT et PATCH, les arguments restants deviennent le corps JSON (et non la chaîne de requête).

## Safety et méthode HTTP

`safety` pilote le **contrôle fail-closed de nene-mcp** ; il est distinct de la sécurité OpenAPI.

| `source.method` | Authentification OpenAPI | `safety` recommandé |
| --- | --- | --- |
| GET | publique | `read` |
| GET | Bearer requis | `read` + définir `NENE_MCP_BEARER_TOKEN` dans l'env MCP |
| POST / PUT / PATCH / DELETE | Bearer requis | **`write`** (fail-closed sans Bearer dans l'env) |

Ne marquez **pas** `"safety": "read"` un **POST** protégé par Bearer en comptant sur le fail-closed : si aucun token n'est défini, nene-mcp enverra la requête sans Bearer et l'API retournera 401. Voir [Outils d'écriture & Bearer — libellé `safety` et méthode HTTP](/fr/howto/write-tools-bearer#safety-label-vs-http-method).

## Erreurs de validation

Un JSON invalide, des noms en double ou des champs obligatoires manquants font échouer `tools/list` avec une erreur JSON-RPC sans information sensible.

## Exemple

Exemple health complet pour NeNe : [Exemple de catalogue health pour NeNe](/fr/howto/health-catalog-example).
