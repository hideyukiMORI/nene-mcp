# Erste Schritte

nene-mcp ergänzt jede HTTP-API über einen NENE2-kompatiblen Tool-Katalog um **stdio-MCP**-Unterstützung.

## Voraussetzungen

- PHP **8.2+**, [Composer](https://getcomposer.org/), MCP-Host (Cursor, …)

## Installation

```bash
composer require hideyukimori/nene-mcp:^0.1
```

Prüfen Sie auf [Packagist](https://packagist.org/packages/hideyukimori/nene-mcp), welches Versions-Tag aktuell ist. Nennt die Dokumentation eine neuere Version als Packagist, verwenden Sie das neueste **veröffentlichte** Versions-Tag, bis Packagist synchronisiert ist.

## Day 0

Solange `tools.json` noch nicht existiert, lassen Sie `NENE_MCP_TOOLS_JSON` weg. Der MCP-Server startet dann nur mit dem eingebauten schreibgeschützten Tool `nene_mcp_about`.

## Weiter

- [Cursor-Einrichtung](/de/tutorial/cursor-setup)
- [NeNe integrieren](/de/howto/integrate-nene)
