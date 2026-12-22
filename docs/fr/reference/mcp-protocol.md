# MCP protocol surface

nene-mcp implémente un **sous-ensemble** de MCP via JSON-RPC délimité par des sauts de ligne sur stdio.

## Supported methods

| Méthode | Description |
| --- | --- |
| `initialize` | Renvoie les informations et les capacités du serveur |
| `tools/list` | Répertorie les outils intégrés et ceux du catalogue |
| `tools/call` | Exécute un outil (intégré ou adossé à HTTP) |
| `notifications/initialized` | Acceptée ; aucune réponse n'est envoyée |

Les méthodes non prises en charge renvoient l'erreur JSON-RPC `-32601`.

## Built-in tool

| Nom | Safety | Description |
| --- | --- | --- |
| `nene_mcp_about` | read | Version du paquet, version de PHP, chemins résolus (aucun secret) |

## Tool list shape

Chaque outil comprend :

- `name`, `title`, `description`
- `inputSchema` (JSON Schema)
- `annotations.readOnlyHint` — `true` lorsque `safety: read`

## tools/call result

Les outils adossés à HTTP renvoient un contenu structuré :

```json
{
  "statusCode": 200,
  "requestId": "...",
  "body": { }
}
```

En cas d'erreur HTTP, le résultat contient `isError: true` ainsi que le contenu structuré.

## Échecs de transport et de connexion

Lorsque la couche TCP/HTTP ne peut pas mener une requête à terme (connexion refusée, échec DNS, délai d'attente dépassé), `tools/call` renvoie une **erreur** JSON-RPC (généralement `-32603`) avec un message court, et non un objet `result` contenant `statusCode`. Ce cas diffère des réponses HTTP 4xx/5xx d'un hôte joignable, qui renvoient toujours un contenu structuré avec `isError: true`.

Vérifiez `NENE_MCP_API_BASE_URL` avec le [test smoke du catalogue](/fr/howto/catalog-smoke-test) avant d'activer les outils d'écriture.

## Protocol version

`initialize` annonce `protocolVersion: 2024-11-05`.
