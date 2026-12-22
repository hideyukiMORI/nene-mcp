# Architecture

```text
┌─────────────────┐     stdio JSON-RPC      ┌──────────────────┐
│  MCP client     │ ◄──────────────────────► │  bin/nene-mcp    │
│  (Cursor, etc.) │                         │  (PHP process)   │
└─────────────────┘                         └────────┬─────────┘
                                                     │ HTTP
                                                     ▼
                                            ┌──────────────────┐
                                            │  Your app        │
                                            │  (NeNe / other)  │
                                            └──────────────────┘
```

## Components

| Piece | Role |
| --- | --- |
| `StdioMcpServer` | Boucle JSON-RPC : initialize, tools/list, tools/call |
| `MergedCatalog` | Outils intégrés + catalogue JSON facultatif |
| `JsonToolCatalog` | Charge et valide `tools.json` |
| `NativeMcpHttpClient` | HTTP vers l'URL de base ; Bearer lu dans l'env ; redirections non suivies |

## Tool execution flow

1. L'hôte MCP envoie `tools/call` avec le nom de l'outil et les arguments
2. Le serveur résout l'outil à partir du catalogue
3. Les outils d'**écriture** vérifient `hasAuthentication()` et échouent sans Bearer
4. La méthode et le chemin HTTP viennent de `source` dans le catalogue ; les paramètres de chemin sont interpolés
5. La réponse est encapsulée en contenu structuré MCP (`statusCode`, `body`, …)

## Configuration

Toute la configuration d'exécution passe par des **variables d'environnement** ; le paquet ne contient aucun fichier de configuration.

Voir [Variables d'environnement](/reference/environment-variables).
