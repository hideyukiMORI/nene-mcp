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

## Composants

| Élément | Rôle |
| --- | --- |
| `StdioMcpServer` | Boucle JSON-RPC : initialize, tools/list, tools/call |
| `MergedCatalog` | Outils intégrés + catalogue JSON facultatif |
| `JsonToolCatalog` | Charge et valide `tools.json` |
| `NativeMcpHttpClient` | Envoie les requêtes HTTP vers l'URL de base ; lit le token Bearer dans l'env ; ne suit pas les redirections |

## Flux d'exécution d'un outil

1. L'hôte MCP envoie `tools/call` avec le nom de l'outil et les arguments
2. Le serveur résout l'outil à partir du catalogue
3. Pour les outils d'**écriture**, le serveur vérifie `hasAuthentication()` et fait échouer l'appel en l'absence de token Bearer
4. Le serveur lit la méthode et le chemin HTTP dans `source` du catalogue, interpole les paramètres de chemin et envoie la requête
5. Le serveur encapsule la réponse dans un contenu structuré MCP (`statusCode`, `body`, …)

## Configuration

Toute la configuration d'exécution passe par des **variables d'environnement** ; le paquet ne contient aucun fichier de configuration.

Voir [Variables d'environnement](/reference/environment-variables).
