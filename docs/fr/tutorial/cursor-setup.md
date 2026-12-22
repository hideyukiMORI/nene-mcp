# Configuration Cursor / MCP

Configurez l'hôte MCP pour lancer `vendor/bin/nene-mcp` en stdio. **Chemins absolus** obligatoires.

## Avec catalogue (typique)

```json
{
  "mcpServers": {
    "nene-mcp": {
      "command": "php",
      "args": ["/CHEMIN/ABS/vendor/bin/nene-mcp"],
      "env": {
        "NENE_MCP_API_BASE_URL": "http://localhost:8080",
        "NENE_MCP_TOOLS_JSON": "/CHEMIN/ABS/your-app/docs/mcp/tools.json"
      }
    }
  }
}
```

## Smoke sans catalogue

Omettez `NENE_MCP_TOOLS_JSON` tant que le fichier n’existe pas.

::: tip Chemins relatifs — piège cwd
Un chemin relatif peut fonctionner **si** le cwd de l'hôte MCP est la racine du projet. Avec un autre cwd (sous-dossier, CI), le catalogue est introuvable. Préférez les **chemins absolus** dans `.cursor/mcp.json` commité.
:::

## Outils d’écriture

Bearer uniquement dans le bloc `env` de l’hôte MCP — jamais dans git. Voir [Outils d’écriture & Bearer](/fr/howto/write-tools-bearer).

## Vérifier

1. Le serveur MCP démarre sans trace de pile sur stderr
2. `tools/list` → `nene_mcp_about` (+ outils catalogue)
3. `tools/call` sur un outil de lecture → statut HTTP + corps JSON

## Équipes frontend / Cursor

`.cursor/mcp.json` dans le dépôt : **chemins absolus par machine**. Remplacez `/CHEMIN/ABS` ou documentez la procédure.

## Voir aussi

- [Intégrer avec NeNe](/fr/howto/integrate-nene)
- [Motifs catalogue NeNe](/fr/howto/neene-catalog-patterns)
