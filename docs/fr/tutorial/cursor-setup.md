# Configuration Cursor / MCP

Configurez l'hôte MCP pour qu'il lance `vendor/bin/nene-mcp` via stdio avec des variables d'environnement. Utilisez des **chemins absolus** pour les arguments de la commande et pour le catalogue.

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

Omettez `NENE_MCP_TOOLS_JSON` tant que le fichier n’existe pas. N’indiquez **pas** de chemin provisoire : si le fichier est introuvable, l’appel à la liste des outils échoue entièrement.

::: tip Chemins relatifs : à éviter, même s'ils fonctionnent parfois
Un chemin relatif peut fonctionner **si** le répertoire de travail (cwd) de l'hôte MCP est la racine du projet. Avec un autre répertoire de travail (sous-dossier, CI), le catalogue est introuvable. Préférez les **chemins absolus** dans le fichier `.cursor/mcp.json` commité.
:::

## Outils d’écriture

Placez le jeton Bearer uniquement dans le bloc `env` de l’hôte MCP, jamais dans git. Voir [Outils d’écriture & Bearer](/fr/howto/write-tools-bearer).

## Vérifier

1. Le serveur MCP démarre sans trace de pile sur stderr
2. `tools/list` → `nene_mcp_about` (+ les outils du catalogue, s'il est configuré)
3. `tools/call` sur un outil de lecture → statut HTTP + corps JSON

## Équipes frontend / Cursor

Si `.cursor/mcp.json` est dans le dépôt, utilisez des **chemins absolus propres à chaque machine**. Remplacez `/CHEMIN/ABS` ou documentez la procédure.

## Voir aussi

- [Intégrer avec NeNe](/fr/howto/integrate-nene)
- [Modèles de catalogue NeNe](/fr/howto/neene-catalog-patterns)
