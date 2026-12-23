# Premiers pas

nene-mcp ajoute **MCP sur stdio** à toute API HTTP via un catalogue compatible NENE2.

## Prérequis

- PHP **8.2+**
- [Composer](https://getcomposer.org/)
- Hôte MCP (Cursor, Claude Desktop, etc.)

## Installation

```bash
composer require hideyukimori/nene-mcp
```

Publié sur [Packagist](https://packagist.org/packages/hideyukimori/nene-mcp). Définissez une contrainte de version pour des essais sur le terrain plus prévisibles :

```bash
composer require hideyukimori/nene-mcp:^0.1
```

Consultez [Packagist](https://packagist.org/packages/hideyukimori/nene-mcp) ou [GitHub Releases](https://github.com/hideyukiMORI/nene-mcp/releases) pour connaître le dernier tag. Si une page de la documentation indique une version plus récente que celle de Packagist, utilisez le **dernier tag publié** jusqu'à la synchronisation de Packagist.

## Clone de développement

```bash
git clone https://github.com/hideyukiMORI/nene-mcp.git
cd nene-mcp
composer install
composer test
```

## Jour 0 — test de fumée avec about uniquement

Tant que `tools.json` n'existe pas, omettez `NENE_MCP_TOOLS_JSON`. Le serveur MCP démarre alors avec le seul outil intégré en lecture seule, `nene_mcp_about` :

```bash
export NENE_MCP_API_BASE_URL=http://localhost:8080
printf '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}\n' | php vendor/bin/nene-mcp
```

## Étapes suivantes

- [Configuration Cursor / MCP](/fr/tutorial/cursor-setup)
- [Intégrer nene-mcp à NeNe](/fr/howto/integrate-nene)
- [Variables d'environnement](/fr/reference/environment-variables)
