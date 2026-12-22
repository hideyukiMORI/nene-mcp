# Security model

nene-mcp setzt eine **MCP-Bridge für die lokale Entwicklung** zu einer vertrauenswürdigen Basis-URL voraus. Das Bedrohungsmodell konzentriert sich auf Fehlkonfigurationen und Katalogfehler.

## Defaults

| Control | Behavior |
| --- | --- |
| Write tools | Fail-closed ohne `NENE_MCP_BEARER_TOKEN` |
| HTTP redirects | Deaktiviert (`follow_location = 0`) – verhindert internes SSRF über Redirects |
| Duplicate tool names | Werden beim Laden des Katalogs abgelehnt (v0.1.3+) |
| Secrets | Bearer nur in der env; niemals im Katalog oder in `nene_mcp_about` |
| JSON-RPC errors | Sichere Meldungen; keine Stacktraces auf stdout |

## SSRF considerations

- Katalogpfade werden an die konfigurierte Basis-URL angehängt
- Absolute URLs in Katalogpfaden erzeugen fehlerhafte Anfragen an den Basis-Host – keine Abrufe von beliebigen Hosts
- Das Folgen von Redirects wurde nach einem FT3-Befund deaktiviert

## Operator responsibilities

- Bearer-Tokens aus git und dem Katalog-JSON heraushalten
- Packagist-Versionen für produktionsnahe Versuche festschreiben
- Einträge mit `safety: write` prüfen, bevor Sie die MCP-Konfiguration weitergeben

## Reporting

Siehe `SECURITY.md` im Repository und die [Sicherheitsrichtlinie](https://github.com/hideyukiMORI/nene-mcp/blob/main/docs/development/security-policy.md) für Implementierende.

Sicherheitstakt der Field Trials: jeder FT mit `N % 3 == 0`.

## Related

- [Write tools & Bearer](/howto/write-tools-bearer)
- [Field trials](/contributing/field-trials)
