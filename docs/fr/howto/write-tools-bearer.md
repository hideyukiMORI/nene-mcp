# Outils d’écriture & Bearer

Les entrées `"safety": "write"` exigent **`NENE_MCP_BEARER_TOKEN`** dans l’environnement du serveur MCP.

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
| Secret manager → env runtime | Sortie `nene_mcp_about` |

## Obtenir un token

Suivre le **schéma de sécurité OpenAPI** :

- **API Bearer / JWT** : émettez ou copiez le jeton via votre flux d'authentification habituel
- **Module TODO NeNe** : OpenAPI utilise **`sessionCookie`** — voir [Motifs catalogue NeNe](/fr/howto/neene-catalog-patterns)
- **Login marqué `write`** : un Bearer dans l'env est requis même si la route HTTP est publique — sur les hôtes à cookies, une valeur **factice** est possible

nene-mcp envoie `Authorization: Bearer …` quand la variable est définie.

## Identifiants dans les arguments MCP

Les mots de passe passés dans les arguments de `tools/call` sont exposés dans les **journaux de l'hôte MCP et les transcriptions de l'agent**. Utilisez uniquement des comptes de développement ; ne commitez jamais de secrets dans le JSON du catalogue ni dans git.

## Outils read

`safety: read` n’exige pas Bearer dans nene-mcp. Un GET protégé par Bearer renvoie **401** si la variable n’est pas définie : définissez `NENE_MCP_BEARER_TOKEN`. Voir [exemple Bearer-native](/fr/howto/bearer-native-bridge-example).

## Libellé safety vs méthode HTTP

Le fail-closed ne s'applique que si `safety` ≠ `read`. Un **POST** protégé par Bearer mais marqué `"safety": "read"` est envoyé en HTTP sans Bearer si la variable d'env n'est pas définie, et l'API répond **401**. Pour les routes de modification protégées par Bearer, utilisez **`write`**. Observé dans F-7 / FT262+.

Les hôtes qui exigent des cookies de session sur les GET ne sont pas couverts par le Bearer seul : [Motifs catalogue NeNe](/fr/howto/neene-catalog-patterns).

## Voir aussi

- [Modèle de sécurité](/fr/explanation/security-model)
- [Variables d’environnement](/fr/reference/environment-variables)
- [Motifs catalogue NeNe](/fr/howto/neene-catalog-patterns)
