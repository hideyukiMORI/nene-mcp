# Autres plateformes

Le même pont MCP stdio fonctionne avec **n'importe quelle API HTTP** dès lors que vous fournissez un catalogue compatible NENE2.

## Frameworks PHP

| Stack | Approche |
| --- | --- |
| Laravel / Symfony / CodeIgniter | `composer require hideyukimori/nene-mcp` ; faites pointer l'URL de base vers votre application |
| PHP sans framework | Exécutez `vendor/bin/nene-mcp` depuis un dépôt de pont ou depuis l'application elle-même |

## Autres langages

Exécutez nene-mcp comme **processus PHP annexe (sidecar)** à côté d'API Node, Python ou Go :

1. L'API expose des endpoints REST documentés avec OpenAPI
2. Générez ou rédigez à la main `tools.json` à partir d'OpenAPI
3. L'hôte MCP lance `php /path/to/vendor/bin/nene-mcp`

## Modèle B — dépôt de pont sans framework

L'essai sur le terrain 7 a validé ce modèle dans une configuration sans framework :

```text
my-api-bridge/
├── composer.json          # requires hideyukimori/nene-mcp
├── docs/mcp/tools.json
└── .cursor/mcp.json       # spawns vendor/bin/nene-mcp
```

Votre API peut être écrite dans n'importe quel langage ; seul le processus MCP requiert PHP 8.2+.

## Hors objectifs

- nene-mcp n'embarque pas d'adaptateurs Laravel/Symfony
- nene-mcp ne génère pas automatiquement de catalogues à partir d'OpenAPI (utilisez l'outillage NENE2/NeNe ou maintenez le JSON à la main)

## Voir aussi

- [Intégrer nene-mcp à NeNe](/howto/integrate-nene)
- [Exemple de pont nativement Bearer](/howto/bearer-native-bridge-example)
- [Format du catalogue d’outils](/reference/catalog-format)
