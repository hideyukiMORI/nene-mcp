# Andere Plattformen

Dieselbe stdio-MCP-Bridge funktioniert mit **jeder HTTP-API**, sofern Sie einen NENE2-kompatiblen Katalog bereitstellen.

## PHP-Frameworks

| Stack | Vorgehen |
| --- | --- |
| Laravel / Symfony / CodeIgniter | `composer require hideyukimori/nene-mcp`; Basis-URL auf Ihre Anwendung richten |
| Reines PHP | `vendor/bin/nene-mcp` aus einem Bridge-Repository oder direkt aus der Anwendung ausführen |

## Andere Sprachen

Betreiben Sie nene-mcp als **PHP-Sidecar-Prozess** neben APIs in Node, Python oder Go:

1. Die API stellt eine per OpenAPI dokumentierte REST-Schnittstelle bereit
2. `tools.json` aus OpenAPI generieren oder von Hand schreiben
3. Der MCP-Host startet `php /path/to/vendor/bin/nene-mcp`

## Muster B – eigenständiges Bridge-Repository

Feldversuch 7 hat dieses Muster (ein separates Bridge-Verzeichnis) in einer Umgebung ohne Framework validiert:

```text
my-api-bridge/
├── composer.json          # requires hideyukimori/nene-mcp
├── docs/mcp/tools.json
└── .cursor/mcp.json       # spawns vendor/bin/nene-mcp
```

Ihre API kann in einer beliebigen Sprache geschrieben sein; nur der MCP-Prozess benötigt PHP 8.2+.

## Nicht-Ziele

- nene-mcp enthält keine Laravel-/Symfony-Adapter
- nene-mcp generiert Kataloge nicht automatisch aus OpenAPI (nutzen Sie die Werkzeuge von NENE2/NeNe oder pflegen Sie das JSON von Hand)

## Verwandte Themen

- [NeNe integrieren](/howto/integrate-nene)
- [Beispiel für eine Bearer-native Bridge](/howto/bearer-native-bridge-example)
- [Format des Tool-Katalogs](/reference/catalog-format)
