# Surface du protocole MCP

nene-mcp implémente un **sous-ensemble** de MCP via JSON-RPC délimité par des sauts de ligne sur stdio.

## Méthodes prises en charge

| Méthode | Description |
| --- | --- |
| `initialize` | Retourne les informations et les capacités du serveur |
| `tools/list` | Répertorie les outils intégrés et ceux du catalogue |
| `tools/call` | Exécute un outil (intégré ou adossé à HTTP) |
| `notifications/initialized` | Acceptée ; aucune réponse n'est envoyée |

Les méthodes non prises en charge retournent l'erreur JSON-RPC `-32601`.

## Outil intégré

| Nom | Safety | Description |
| --- | --- | --- |
| `nene_mcp_about` | read | Version du paquet, version de PHP, chemins résolus (aucun secret) |

## Structure de la liste d'outils

Chaque outil comprend :

- `name`, `title`, `description`
- `inputSchema` (JSON Schema)
- `annotations.readOnlyHint` — `true` lorsque `safety: read`

## Résultat de tools/call

Les outils adossés à HTTP retournent un contenu structuré :

```json
{
  "statusCode": 200,
  "requestId": "...",
  "body": { }
}
```

En cas d'erreur HTTP, le résultat contient `isError: true` ainsi que le contenu structuré.

## Échecs de transport et de connexion

Lorsque la couche TCP/HTTP ne peut pas mener une requête à terme (connexion refusée, échec DNS, délai d'expiration dépassé), `tools/call` retourne une **erreur** JSON-RPC (généralement `-32603`) avec un message court, et non un objet `result` contenant `statusCode`. Ce cas diffère des réponses HTTP 4xx/5xx d'un hôte joignable, qui retournent toujours un contenu structuré avec `isError: true`.

Vérifiez `NENE_MCP_API_BASE_URL` avec le [smoke test du catalogue](/fr/howto/catalog-smoke-test) avant d'activer les outils d'écriture.

## Version du protocole

`initialize` annonce `protocolVersion: 2024-11-05`.
