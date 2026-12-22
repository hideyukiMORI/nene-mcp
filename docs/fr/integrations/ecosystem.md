# Carte de l'écosystème

nene-mcp est l'un des éléments de l'écosystème NeNe / NENE2 de hideyukiMORI.

| Projet | Rôle | Documentation |
| --- | --- | --- |
| **NeNe** | Petit framework PHP (application de référence) | [GitHub](https://github.com/hideyukiMORI/NeNe) |
| **NENE2** | Framework PHP de production + OpenAPI + documentation MCP | [hideyukimori.github.io/NENE2](https://hideyukimori.github.io/NENE2/) |
| **nene-mcp** | Pont MCP stdio autonome (ce paquet) | Vous êtes ici |
| **nene2-js** | Client TypeScript pour les API JSON NENE2 | [hideyukimori.github.io/nene2-js](https://hideyukimori.github.io/nene2-js/) |
| **nene2-python** | Portage Python de NENE2 (parité fonctionnelle) | [GitHub](https://github.com/hideyukiMORI/nene2-python) |

## Répartition des responsabilités

```text
Your HTTP API  ←—— nene-mcp (stdio MCP)  ←—— Cursor / Claude / agents
       ↑
  NENE2 / NeNe / Laravel / Node / …
```

- **NENE2** prend en charge le runtime PHP, le routage, OpenAPI et Problem Details
- **nene2-js** prend en charge le fetch typé depuis Node ou les navigateurs, mais pas MCP
- **nene-mcp** prend en charge le transport MCP sur stdio et le proxy HTTP, mais pas le cœur du framework

## Matrice d'installation

| Objectif | Paquet |
| --- | --- |
| MCP dans Cursor avec une API locale | `composer require hideyukimori/nene-mcp` |
| Framework d'API PHP | `composer require hideyukimori/nene2` |
| Client TS pour le REST de NENE2 | `npm i @hideyukimori/nene2-client` |

## Liens croisés

Lorsque vous documentez des intégrations, renvoyez vers la documentation des projets voisins plutôt que de dupliquer les détails internes des frameworks.
