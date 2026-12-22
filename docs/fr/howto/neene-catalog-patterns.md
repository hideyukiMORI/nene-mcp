# Motifs catalogue NeNe

Cette page décrit les conventions propres à NeNe pour faire correspondre `docs/api/openapi.yaml` à `docs/mcp/tools.json`. nene-mcp ne contient **aucun code NeNe** ; ces modèles proviennent de l’API REST d’exemple de NeNe.

## Paramètres de chemin (`id_{param}`)

NeNe utilise souvent des segments **clé-valeur**, et non de simples segments OpenAPI `{param}`.

| Chemin OpenAPI | `path` catalogue | Arguments `tools/call` |
| --- | --- | --- |
| `/todo/item/id_{id}` | `/todo/item/id_{id}` | `{ "id": "42" }` → HTTP `/todo/item/id_42` |

**Erreur fréquente :** `/todo/item/{id}` → NeNe répond **405** (la route attend `id_{id}`).

## URL de base et `URI_ROOT`

`NENE_MCP_API_BASE_URL` = origine + préfixe de déploiement éventuel. Les `path` du catalogue s’y ajoutent.

| Déploiement | `NENE_MCP_API_BASE_URL` | Chemin catalogue |
| --- | --- | --- |
| Racine | `http://localhost:8080` | `/health/index` |
| `URI_ROOT=/mybiz/` | `http://localhost:8080/mybiz` | `/health/index` |

Symptôme d'une incohérence : **404** sur health ou TODO — vérifiez l'`URI_ROOT` de NeNe et le préfixe de chemin du reverse proxy.

## Auth session cookie (module TODO)

Le document OpenAPI de NeNe déclare **`sessionCookie`** sur `/todo/*` et sur les appels qui suivent le login, et non Bearer.

nene-mcp :

- Envoie **`Authorization: Bearer …`** si `NENE_MCP_BEARER_TOKEN` est défini
- **Ne conserve pas** les cookies entre appels MCP

Un flux **login → listTodos → createTodo** ne fonctionne **pas** de bout en bout sur l’application d’exemple NeNe standard, à moins d’adapter l’authentification côté hôte.

## CSRF (`X-CSRF-Token`)

Les écritures TODO exigent l’en-tête **`X-CSRF-Token`** (jeton renvoyé par le login) en plus du cookie. nene-mcp **n’envoie pas** cet en-tête : les écritures échoueraient donc même si les cookies étaient conservés. Voir [NeNe #380](https://github.com/hideyukiMORI/NeNe/issues/380) au sujet d’une authentification Bearer facultative destinée aux agents.

## Outils d’écriture et bootstrap login

`safety: write` exige un jeton Bearer dans l'env (fail-closed). Si la route de login est publique et ignore les jetons Bearer, un **Bearer factice** permet de satisfaire le contrôle fail-closed.

Les identifiants dans les arguments MCP apparaissent dans les **transcriptions de l'agent** et les journaux de l'hôte : utilisez uniquement des comptes de développement et ne commitez jamais de secrets.

## Voir aussi

- [Intégrer avec NeNe](/fr/howto/integrate-nene)
- [Outils d’écriture & Bearer](/fr/howto/write-tools-bearer)
- [Exemple catalogue health](/fr/howto/health-catalog-example)
