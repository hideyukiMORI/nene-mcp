# Configuration Cursor / MCP

Configurez l'hôte MCP pour qu'il lance `vendor/bin/nene-mcp` via stdio avec des variables d'environnement.

## Avec catalogue (typique)

Utilisez des **chemins absolus** pour les arguments de `php` et pour `NENE_MCP_TOOLS_JSON` :

```json
{
  "mcpServers": {
    "nene-mcp": {
      "command": "php",
      "args": ["/ABS/PATH/vendor/bin/nene-mcp"],
      "env": {
        "NENE_MCP_API_BASE_URL": "http://localhost:8080",
        "NENE_MCP_TOOLS_JSON": "/ABS/PATH/your-app/docs/mcp/tools.json"
      }
    }
  }
}
```

## Test de fumée sans catalogue

Omettez `NENE_MCP_TOOLS_JSON` tant que le fichier de catalogue n'existe pas :

```json
{
  "mcpServers": {
    "nene-mcp": {
      "command": "php",
      "args": ["/ABS/PATH/vendor/bin/nene-mcp"],
      "env": {
        "NENE_MCP_API_BASE_URL": "http://localhost:8080"
      }
    }
  }
}
```

Ne faites **pas** pointer `NENE_MCP_TOOLS_JSON` vers un chemin provisoire : si le fichier est introuvable, `tools/list` échoue entièrement.

::: tip Chemins relatifs : à éviter, même s'ils fonctionnent parfois
Si l'hôte MCP démarre avec la racine de votre projet comme répertoire de travail (cwd), `docs/mcp/tools.json` peut être résolu, mais **uniquement sur votre machine**. Les collègues qui ouvrent un sous-dossier ou un paquet d'un monorepo, ainsi que les agents de CI dont le cwd est différent, obtiendront **catalogue introuvable**, sans erreur HTTP. Utilisez des **chemins absolus** dans les modèles `.cursor/mcp.json` commités, ou documentez comment chaque développeur doit y substituer son propre chemin.
:::

## Outils d'écriture

Lorsque le catalogue contient des entrées `"safety": "write"`, placez le jeton Bearer uniquement dans le bloc `env` de l'hôte MCP, jamais dans git :

```json
"env": {
  "NENE_MCP_API_BASE_URL": "http://localhost:8080",
  "NENE_MCP_TOOLS_JSON": "/ABS/PATH/docs/mcp/tools.json",
  "NENE_MCP_BEARER_TOKEN": "your-session-token"
}
```

Voir [Outils d'écriture & Bearer](/fr/howto/write-tools-bearer).

## Vérifier

1. Le serveur MCP démarre sans trace de pile sur stderr
2. `tools/list` → `nene_mcp_about` (+ les outils du catalogue, s'il est configuré)
3. `tools/call` sur un outil de lecture → statut HTTP + corps JSON
