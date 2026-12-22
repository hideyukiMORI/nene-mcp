# Outils d’écriture & Bearer

Les entrées de catalogue marquées `"safety": "write"` exigent **`NENE_MCP_BEARER_TOKEN`** dans l’environnement du serveur MCP.

## Fail-closed

Sans Bearer, `tools/call` renvoie une erreur JSON-RPC **sans envoyer de requête HTTP** :

```text
Write tool "myTool" requires bearer authentication. Set NENE_MCP_BEARER_TOKEN in the MCP server environment.
```

## Où mettre le token

| OK | Interdit |
| --- | --- |
| Bloc `env` de l'hôte MCP | `tools.json` |
| Environnement OS du processus MCP | Commits git |
| Gestionnaire de secrets → env à l'exécution | Sortie `nene_mcp_about` |

## Obtenir un token

Suivez le **schéma de sécurité OpenAPI** de votre API :

- **API Bearer / JWT** : émettez ou copiez le jeton via votre flux d'authentification habituel
- **Module TODO NeNe** : OpenAPI utilise **`sessionCookie`**, et non Bearer — voir [Modèles de catalogue NeNe](/fr/howto/neene-catalog-patterns) (l'accès authentifié au module TODO via MCP exige la prise en charge de Bearer côté hôte ou une autre API)
- **Login marqué `write`** : un jeton Bearer dans l'env est requis même si la route HTTP est publique ; sur les hôtes à cookies, une valeur **factice** suffit à satisfaire le contrôle fail-closed

nene-mcp envoie `Authorization: Bearer …` quand la variable est définie.

## Identifiants dans les arguments MCP

Les mots de passe passés dans les arguments de `tools/call` sont exposés dans les **journaux de l'hôte MCP et les transcriptions de l'agent**. Utilisez uniquement des comptes de développement ; ne commitez jamais de secrets dans le JSON du catalogue ni dans git.

## Outils read

Les outils `safety: read` n’exigent pas de jeton Bearer dans nene-mcp ; si la variable est définie, le jeton est aussi envoyé sur les requêtes GET. Un GET protégé par Bearer renvoie **401** si la variable n’est pas définie : définissez `NENE_MCP_BEARER_TOKEN`. Voir l’[exemple de pont nativement Bearer](/fr/howto/bearer-native-bridge-example).

## Libellé safety vs méthode HTTP

Le fail-closed ne s'applique que si `safety` ≠ `read`. Un **POST** protégé par Bearer mais marqué `"safety": "read"` est envoyé en HTTP sans Bearer si la variable d'env n'est pas définie, et l'API répond **401**. Pour les routes de modification protégées par Bearer, utilisez **`write`**. Cette erreur a été observée à partir de l'essai sur le terrain 262 (constat F-7).

Les hôtes qui exigent des cookies de session sur les GET ne sont pas couverts par le Bearer seul : voir [Modèles de catalogue NeNe](/fr/howto/neene-catalog-patterns).

## Voir aussi

- [Modèle de sécurité](/fr/explanation/security-model)
- [Variables d’environnement](/fr/reference/environment-variables)
- [Modèles de catalogue NeNe](/fr/howto/neene-catalog-patterns)
