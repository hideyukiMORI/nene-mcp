# Intégrer nene-mcp à NeNe

nene-mcp ne contient **aucun code spécifique à NeNe**. NeNe est un hôte parmi d'autres, qui fournit un document OpenAPI et `docs/mcp/tools.json`.

## Démarrer NeNe d'abord

La documentation de nene-mcp suppose une **application HTTP NeNe en cours d'exécution**. Si vous n'en avez pas encore :

1. Cloner NeNe : [github.com/hideyukiMORI/NeNe](https://github.com/hideyukiMORI/NeNe)
2. `composer install` à la racine
3. Démarrer l'app — Docker (`compose.yaml`) ou PHP installé sur l'hôte ; voir `docs/development/docker.md` dans NeNe
4. Vérifier que l'application répond en HTTP (par ex. `GET /health/index` sur votre URL de base)

Ajoutez ensuite nene-mcp au **même projet** (ou à un dépôt de pont ayant accès au même répertoire vendor) :

```bash
composer require hideyukimori/nene-mcp:^0.1
```

## Prérequis

- Application NeNe exécutée en local (Docker ou PHP installé sur l'hôte)
- Extension PHP **ext-intl** sur l'hôte si vous exécutez NeNe sans Docker (les images Docker NeNe l'incluent)
- Chemins **absolus** dans la configuration de l'hôte MCP ([Configuration Cursor](/fr/tutorial/cursor-setup))

## Étapes

1. Exposer des endpoints REST documentés avec OpenAPI (convention NeNe).
2. Committer `docs/mcp/tools.json` — format compatible NENE2 ([référence catalogue](/fr/reference/catalog-format)). Commencer par l'[exemple health](/fr/howto/health-catalog-example).
3. Configurer l'hôte MCP avec des chemins absolus vers `vendor/bin/nene-mcp` et `tools.json`.
4. **Tester** les outils de lecture ([smoke test](/fr/howto/catalog-smoke-test)) avant d'activer les outils d'écriture.
5. Pour les routes TODO et de session de NeNe, lire les [patterns de catalogue NeNe](/fr/howto/neene-catalog-patterns) (paramètres de chemin, préfixe de déploiement, session ou Bearer).

::: warning Chemin absolu du catalogue
Utilisez un chemin **absolu** pour `NENE_MCP_TOOLS_JSON`. Les chemins relatifs dépendent du répertoire de travail du processus MCP : Cursor peut le démarrer dans un répertoire où le catalogue est introuvable.
:::

::: info Limite liée aux cookies de session de NeNe
L'application d'exemple NeNe protège `/todo/*` par **cookies de session**. nene-mcp est un **proxy Bearer sans état** : il ne conserve pas les cookies entre les appels MCP. Le health et les autres lectures publiques fonctionnent ; en revanche, l'enchaînement **login → liste → création** sur le module TODO d'exemple ne fonctionne pas de bout en bout sans modifier l'authentification côté hôte. Détails : [Patterns de catalogue NeNe](/fr/howto/neene-catalog-patterns).
:::

## URL de base (`NENE_MCP_API_BASE_URL`)

Cette valeur doit correspondre à l'URL à laquelle NeNe répond réellement (préfixe `URI_ROOT` ou de reverse proxy inclus). Par exemple, définissez `http://localhost:8080/mybiz` et conservez des chemins de catalogue comme `/health/index`. Un préfixe erroné provoque une erreur HTTP **404**. Voir [Patterns de catalogue NeNe](/fr/howto/neene-catalog-patterns).

## Alias d'environnement

| nene-mcp | NENE2 |
| --- | --- |
| `NENE_MCP_API_BASE_URL` | `NENE2_LOCAL_API_BASE_URL` |
| `NENE_MCP_TOOLS_JSON` | `NENE2_LOCAL_TOOLS_JSON` |

## Problèmes de mise en route de NeNe

Si les prérequis Docker ou les extensions de NeNe bloquent l'intégration, ouvrez des Issues dans le **dépôt NeNe** : nene-mcp ne documente que le pont.

## Voir aussi

- [Autres plateformes](/fr/howto/other-platforms)
- [Écosystème](/fr/integrations/ecosystem)
- [Patterns de catalogue NeNe](/fr/howto/neene-catalog-patterns)
