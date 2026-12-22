# Ecosystem map

nene-mcp est l'un des éléments de l'écosystème NeNe / NENE2 de hideyukiMORI.

| Project | Role | Docs |
| --- | --- | --- |
| **NeNe** | Petit framework PHP (application de référence) | [GitHub](https://github.com/hideyukiMORI/NeNe) |
| **NENE2** | Framework PHP de production + OpenAPI + documentation MCP | [hideyukimori.github.io/NENE2](https://hideyukimori.github.io/NENE2/) |
| **nene-mcp** | Pont MCP stdio autonome (ce paquet) | Vous êtes ici |
| **nene2-js** | Client TypeScript pour les API JSON NENE2 | [hideyukimori.github.io/nene2-js](https://hideyukimori.github.io/nene2-js/) |
| **nene2-python** | Portage Python à parité | [GitHub](https://github.com/hideyukiMORI/nene2-python) |

## Boundaries

```text
Your HTTP API  ←—— nene-mcp (stdio MCP)  ←—— Cursor / Claude / agents
       ↑
  NENE2 / NeNe / Laravel / Node / …
```

- **NENE2** prend en charge le runtime PHP, le routage, OpenAPI et Problem Details
- **nene2-js** prend en charge le fetch typé depuis Node ou les navigateurs, mais pas MCP
- **nene-mcp** prend en charge le protocole MCP sur stdio et le proxy HTTP, mais pas le cœur du framework

## Install matrix

| Goal | Package |
| --- | --- |
| MCP dans Cursor avec une API locale | `composer require hideyukimori/nene-mcp` |
| Framework d'API PHP | `composer require hideyukimori/nene2` |
| Client TS pour le REST de NENE2 | `npm i @hideyukimori/nene2-client` |

## Cross-links

Lorsque vous documentez des intégrations, liez la documentation des projets voisins plutôt que de dupliquer les détails internes des frameworks.
