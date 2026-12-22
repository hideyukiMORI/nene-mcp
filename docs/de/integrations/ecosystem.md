# Ecosystem map

nene-mcp ist ein Baustein des NeNe-/NENE2-Ökosystems von hideyukiMORI.

| Project | Role | Docs |
| --- | --- | --- |
| **NeNe** | Kleines PHP-Framework (Referenzanwendung) | [GitHub](https://github.com/hideyukiMORI/NeNe) |
| **NENE2** | Produktionsreifes PHP-Framework + OpenAPI + MCP-Dokumentation | [hideyukimori.github.io/NENE2](https://hideyukimori.github.io/NENE2/) |
| **nene-mcp** | Eigenständige stdio-MCP-Bridge (dieses Paket) | Sie sind hier |
| **nene2-js** | TypeScript-Client für NENE2-JSON-APIs | [hideyukimori.github.io/nene2-js](https://hideyukimori.github.io/nene2-js/) |
| **nene2-python** | Funktionsgleiche Python-Portierung | [GitHub](https://github.com/hideyukiMORI/nene2-python) |

## Boundaries

```text
Your HTTP API  ←—— nene-mcp (stdio MCP)  ←—— Cursor / Claude / agents
       ↑
  NENE2 / NeNe / Laravel / Node / …
```

- **NENE2** ist zuständig für PHP-Laufzeit, Routing, OpenAPI und Problem Details
- **nene2-js** ist zuständig für typisierte Abrufe aus Node und Browsern – nicht für MCP
- **nene-mcp** ist zuständig für das stdio-MCP-Protokoll + HTTP-Proxy – nicht für den Framework-Kern

## Install matrix

| Goal | Package |
| --- | --- |
| MCP in Cursor gegen eine lokale API | `composer require hideyukimori/nene-mcp` |
| PHP API framework | `composer require hideyukimori/nene2` |
| TS client for NENE2 REST | `npm i @hideyukimori/nene2-client` |

## Cross-links

Verlinken Sie beim Dokumentieren von Integrationen auf die Dokumentation der Schwesterprojekte, statt Framework-Interna zu duplizieren.
