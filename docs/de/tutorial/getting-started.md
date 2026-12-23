# Erste Schritte

nene-mcp ergänzt jede HTTP-API über einen NENE2-kompatiblen Tool-Katalog um **stdio-MCP**-Unterstützung.

## Voraussetzungen

- PHP **8.2+**
- [Composer](https://getcomposer.org/)
- Ein MCP-Host (Cursor, Claude Desktop usw.)

## Installation

```bash
composer require hideyukimori/nene-mcp
```

Veröffentlicht auf [Packagist](https://packagist.org/packages/hideyukimori/nene-mcp). Geben Sie für besser vorhersehbare Field Trials eine Versionsbeschränkung an:

```bash
composer require hideyukimori/nene-mcp:^0.1
```

Prüfen Sie auf [Packagist](https://packagist.org/packages/hideyukimori/nene-mcp) oder unter [GitHub Releases](https://github.com/hideyukiMORI/nene-mcp/releases), welches Versions-Tag aktuell ist. Nennt eine Dokumentationsseite eine neuere Version als Packagist, verwenden Sie das neueste **veröffentlichte** Versions-Tag, bis Packagist synchronisiert ist.

## Klon für die Entwicklung

```bash
git clone https://github.com/hideyukiMORI/nene-mcp.git
cd nene-mcp
composer install
composer test
```

## Day 0

Solange `tools.json` noch nicht existiert, lassen Sie `NENE_MCP_TOOLS_JSON` weg. Der MCP-Server startet dann nur mit dem eingebauten, rein lesenden Tool `nene_mcp_about`:

```bash
export NENE_MCP_API_BASE_URL=http://localhost:8080
printf '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}\n' | php vendor/bin/nene-mcp
```

## Nächste Schritte

- [Cursor-Einrichtung](/de/tutorial/cursor-setup)
- [NeNe integrieren](/de/howto/integrate-nene)
- [Umgebungsvariablen](/de/reference/environment-variables)
