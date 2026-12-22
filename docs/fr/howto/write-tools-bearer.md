# Outils d’écriture & Bearer

Les entrées de catalogue marquées `"safety": "write"` exigent **`NENE_MCP_BEARER_TOKEN`** dans l’environnement du serveur MCP.

## Fail-closed

Sans jeton Bearer, `tools/call` renvoie une erreur JSON-RPC **sans envoyer de requête HTTP** :

```text
Write tool "myTool" requires bearer authentication. Set NENE_MCP_BEARER_TOKEN in the MCP server environment.
```

Cela évite des écritures anonymes silencieuses lorsqu’un opérateur oublie de configurer l’authentification.

## Où placer le jeton

| OK | Interdit |
| --- | --- |
| Bloc `env` de l'hôte MCP (Cursor, Claude Desktop) | `tools.json` |
| Environnement OS du processus MCP | Commits git |
| Gestionnaire de secrets → env à l'exécution | Sortie `nene_mcp_about` |

## Obtenir un jeton

Suivez ce que définit le **schéma de sécurité OpenAPI** de votre API :

- **API Bearer / JWT** : obtenez le jeton via votre flux d'authentification
- **Module TODO d’exemple de NeNe** : OpenAPI utilise **`sessionCookie`**, et non Bearer — voir [Modèles de catalogue NeNe](/fr/howto/neene-catalog-patterns) (l'accès authentifié au module TODO via MCP exige la prise en charge de Bearer côté hôte ou une autre API)
- **Outils de login marqués `write`** : nene-mcp exige un jeton Bearer dans l'env même si la route HTTP de login est publique ; sur les hôtes à cookies, une valeur **factice** suffit à satisfaire le contrôle fail-closed pendant l’amorçage

nene-mcp transmet le jeton sous la forme `Authorization: Bearer …` dans les appels HTTP quand la variable d’env est définie.

## Identifiants dans les arguments MCP

Les mots de passe que des outils de login ou d’écriture reçoivent dans les arguments de `tools/call` sont exposés dans les **journaux de l'hôte MCP et les transcriptions de l'agent**. Utilisez uniquement des comptes de développement ; ne commitez jamais de secrets dans le JSON du catalogue ni dans git.

## Outils de lecture

Les outils `safety: read` n’exigent pas de jeton Bearer dans nene-mcp ; si la variable est définie, le jeton est aussi envoyé sur les requêtes GET.

**GET protégé par Bearer :** si l’API renvoie **401** sur un outil de lecture, définissez quand même `NENE_MCP_BEARER_TOKEN` : nene-mcp ne bloque pas l’appel en l’absence de jeton, mais l’API hôte applique toujours l’authentification. Voir l’[exemple de pont nativement Bearer](/fr/howto/bearer-native-bridge-example).

## Libellé `safety` et méthode HTTP {#safety-label-vs-http-method}

Le fail-closed de nene-mcp ne s’applique que si la valeur `safety` du catalogue n’est **pas** `read`. nene-mcp ne déduit **pas** l’authentification à partir d’OpenAPI : c’est l’opérateur qui définit le libellé.

| Erreur | Comportement MCP | Symptôme |
| --- | --- | --- |
| `POST` / `PUT` / `PATCH` / `DELETE` marqué `"safety": "read"` alors que l’API exige Bearer | La requête HTTP est envoyée **même sans** jeton Bearer dans l’env | HTTP **401**, `isError: true` — pas de fail-closed JSON-RPC |
| Même route marquée `"safety": "write"` | Bloquée avant HTTP sans Bearer dans l’env | Erreur JSON-RPC : authentification Bearer requise |

**Règle :** pour les routes de modification, choisissez `safety` selon la façon dont l’API applique l’authentification, et non selon une sémantique métier de « lecture seule ». Les routes de modification qui exigent Bearer doivent utiliser `"safety": "write"` (ou définissez `NENE_MCP_BEARER_TOKEN` même si elles sont marquées `read`, comme pour un GET protégé).

Cette erreur a été observée dans des tests adverses à partir de l'essai sur le terrain 262 (constat F-7).

Les hôtes qui exigent des **cookies de session** sur les GET ne sont pas couverts par le Bearer seul : voir [Modèles de catalogue NeNe](/fr/howto/neene-catalog-patterns).

## Voir aussi

- [Modèle de sécurité](/fr/explanation/security-model)
- [Variables d’environnement](/fr/reference/environment-variables)
- [Modèles de catalogue NeNe](/fr/howto/neene-catalog-patterns)
