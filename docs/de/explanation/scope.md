# Scope & mission

nene-mcp ist eine **eigenständige Composer-MCP-Bridge** für das NeNe-Ökosystem und generische HTTP-Anwendungen.

## Mission

Integratoren führen `composer require hideyukimori/nene-mcp` aus, konfigurieren MCP und können sich auf das Lese-/Schreibverhalten des HTTP-Proxys verlassen, **ohne den Quellcode zu lesen**.

## In scope

- stdio-JSON-RPC-MCP-Server (`initialize`, `tools/list`, `tools/call`)
- NENE2-kompatible, committete `tools.json`-Kataloge
- HTTP-Proxy zur konfigurierten Basis-URL + Katalogpfaden
- Eingebautes Metadaten-Tool `nene_mcp_about`
- Fail-closed-Schreib-Tools, Schutz vor SSRF über Redirects, Katalogvalidierung

## Out of scope

- Änderungen am Kern des NeNe-Frameworks (Issues im NeNe-Repository anlegen)
- Automatische Codegenerierung OpenAPI → tools.json (Aufgabe des Hosts)
- MCP-Transporte außer stdio (HTTP/SSE-Servermodus)
- Endnutzer-Oberfläche oder Lokalisierung von MCP-Fehlermeldungen

## Philosophy

Übernommen von [NeNe](https://github.com/hideyukiMORI/NeNe):

- Klein, explizit, leicht zu überprüfen
- OpenAPI bzw. Katalog als Vertrag
- Issue-gesteuerte Änderungen, eng gefasste PRs
- MCP als Composer-Paket im **Plugin-Stil** – nicht als Teil des Framework-Kerns

## Related

- [Architektur](/explanation/architecture)
- [Ökosystem](/integrations/ecosystem)
