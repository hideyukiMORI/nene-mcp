# Patterns de catalogue NeNe

Cette page décrit les conventions propres à NeNe pour faire correspondre `docs/api/openapi.yaml` à `docs/mcp/tools.json`. nene-mcp ne contient **aucun code NeNe** ; ces patterns proviennent de l'API REST d'exemple de NeNe.

## Paramètres de chemin (`id_{param}`)

NeNe utilise souvent des segments **clé-valeur**, et non de simples segments OpenAPI `{param}`.

| Chemin OpenAPI | `path` catalogue | Arguments `tools/call` |
| --- | --- | --- |
| `/todo/item/id_{id}` | `/todo/item/id_{id}` | `{ "id": "42" }` → HTTP `/todo/item/id_42` |

nene-mcp remplace chaque token `{name}` de `path` par la valeur de l'argument (encodée pour l'URL).

**Erreur fréquente :** écrire `/todo/item/{id}` dans le style OpenAPI générique → NeNe répond **405**, car la route attend `id_{id}`.

```json
{
  "name": "getTodoById",
  "safety": "read",
  "source": {
    "type": "openapi",
    "operationId": "getTodo",
    "method": "GET",
    "path": "/todo/item/id_{id}"
  },
  "inputSchema": {
    "type": "object",
    "properties": { "id": { "type": "string" } },
    "required": ["id"],
    "additionalProperties": false
  }
}
```

Voir aussi [JSON du catalogue — paramètres de chemin](/fr/reference/catalog-format).

## URL de base et `URI_ROOT`

`NENE_MCP_API_BASE_URL` correspond à l'**origine + préfixe de déploiement éventuel** où NeNe répond en HTTP. Les valeurs `path` du catalogue s'y ajoutent.

| Déploiement NeNe | `NENE_MCP_API_BASE_URL` | Chemin catalogue |
| --- | --- | --- |
| Racine (`http://localhost:8080/health/index`) | `http://localhost:8080` | `/health/index` |
| Sous-répertoire `URI_ROOT=/mybiz/` | `http://localhost:8080/mybiz` | `/health/index` |

**Symptôme d'une incohérence :** HTTP **404** sur les outils health ou métier, avec `isError: true` — vérifiez l'`URI_ROOT` de NeNe et le préfixe de chemin du reverse proxy (voir la [documentation de déploiement de NeNe](https://github.com/hideyukiMORI/NeNe)).

Ne placez **pas** le préfixe uniquement dans les chemins du catalogue alors que l'URL de base pointe sur la racine de l'hôte, sauf si cela correspond au routage réel de NeNe.

## Authentification par cookie de session (module TODO)

Le document OpenAPI de NeNe déclare **`sessionCookie`** sur `/todo/*` et sur les appels qui suivent `/session/login`, et non Bearer.

À ce jour, nene-mcp :

- Envoie **`Authorization: Bearer …`** si `NENE_MCP_BEARER_TOKEN` est défini
- **Ne conserve pas** `Set-Cookie` entre les requêtes MCP `tools/call` (HTTP sans état)

Un flux construit à partir de la seule documentation (**login → listTodos → createTodo**) ne fonctionne donc pas de bout en bout via MCP seul sur l'**application d'exemple NeNe standard** : `sessionLogin` peut retourner 200, mais l'appel suivant n'a pas de cookie de session.

| Objectif | Approche pratique |
| --- | --- |
| Health / lectures publiques | Fonctionne avec MCP comme documenté |
| Module TODO de NeNe via MCP | Ajouter à NeNe une authentification compatible Bearer, ou utiliser un hôte ou une API conçus pour les tokens Bearer |
| Pont personnalisé | Hors périmètre de nene-mcp, sauf si un ADR ajoute un stockage facultatif des cookies |

Il s'agit d'une limite du **modèle d'authentification de l'hôte**, et non d'un bug du JSON du catalogue.

## CSRF (`X-CSRF-Token`)

Les routes TODO **POST/PUT/DELETE** de NeNe déclarent la sécurité **`csrfToken`** dans OpenAPI. Après le login, l'API retourne `Data.csrfToken` et attend cet en-tête :

```http
X-CSRF-Token: <token from login>
```

sur les requêtes de modification, en plus du cookie de session.

**Constaté (FT215) :** `POST /todo/index` avec un cookie de session mais **sans** `X-CSRF-Token` → `CSRF-TOKEN-INVALID`. Avec l'en-tête, la requête aboutit.

À ce jour, nene-mcp :

- Envoie **uniquement** `Authorization: Bearer …` (facultatif) et `Content-Type` — l'en-tête `X-CSRF-Token` n'est **pas** pris en charge
- Ne reporte **pas** les champs de la réponse de login dans les en-têtes HTTP suivants
- Ne dispose, dans le JSON du catalogue, d'aucun champ pour des en-têtes propres à une requête

Ainsi, même si les cookies de session étaient conservés, **les outils d'écriture NeNe via MCP échoueraient toujours au contrôle CSRF**, à moins que l'hôte n'ajoute des écritures avec Bearer seul ou que nene-mcp ne prenne en charge ces en-têtes et cookies (hors périmètre, sauf si un ADR l'ajoute).

| Étape | Application NeNe dans le navigateur | nene-mcp |
| --- | --- | --- |
| Login | Définit le cookie + stocke le token CSRF | `sessionLogin` peut retourner `csrfToken`, mais uniquement dans le corps de la réponse de l'outil |
| Créer un todo | Cookie + `X-CSRF-Token` | Ni stockage de cookies ni en-tête CSRF → **échec** |

Voir [NeNe #380](https://github.com/hideyukiMORI/NeNe/issues/380) au sujet d'une authentification Bearer facultative destinée aux agents.

## Outils d'écriture et amorçage de la connexion

Les outils marqués `"safety": "write"` exigent `NENE_MCP_BEARER_TOKEN` dans l'env du processus MCP ; sans ce token, ils sont bloqués **avant l'envoi de toute requête HTTP** (fail-closed).

La route `/session/login` de NeNe accepte les POST non authentifiés, mais nene-mcp bloque quand même l'outil de login du catalogue si aucun token Bearer n'est défini dans l'env. Sur les hôtes où le login est public et où son endpoint ignore les tokens Bearer, les opérateurs peuvent définir un token **factice** pour satisfaire le contrôle fail-closed.

**Identifiants dans les arguments MCP :** les valeurs `user_id` / `user_pass` passées à `tools/call` apparaissent dans les transcriptions de l'agent et les journaux de l'hôte. En développement, préférez des comptes de test définis par l'env ; ne committez jamais de secrets.

## Voir aussi

- [Intégrer nene-mcp à NeNe](/fr/howto/integrate-nene)
- [Outils d'écriture & Bearer](/fr/howto/write-tools-bearer)
- [Exemple de catalogue health pour NeNe](/fr/howto/health-catalog-example)
