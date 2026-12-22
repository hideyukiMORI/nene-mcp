# Security model

nene-mcp geht davon aus, dass es als **MCP-Bridge für die lokale Entwicklung** zu einer vertrauenswürdigen Basis-URL eingesetzt wird. Das Bedrohungsmodell konzentriert sich auf Fehlkonfigurationen und Katalogfehler.

## Defaults

| Schutzmaßnahme | Verhalten |
| --- | --- |
| Schreib-Tools | Fail-closed ohne `NENE_MCP_BEARER_TOKEN` |
| HTTP-Redirects | Deaktiviert (`follow_location = 0`) – verhindert SSRF auf interne Hosts über Redirects |
| Doppelte Tool-Namen | Werden beim Laden des Katalogs abgelehnt (v0.1.3+) |
| Secrets | Bearer nur in der env; niemals im Katalog oder in `nene_mcp_about` |
| JSON-RPC-Fehler | Sichere Meldungen; keine Stacktraces auf stdout |

## SSRF considerations

- Katalogpfade werden an die konfigurierte Basis-URL angehängt
- Absolute URLs in Katalogpfaden erzeugen fehlerhafte Anfragen an den Basis-Host – keine Abrufe von beliebigen Hosts
- Das Folgen von Redirects wurde nach einem Befund in Feldversuch 3 (FT3) deaktiviert

## Operator responsibilities

- Bearer-Tokens aus git und dem Katalog-JSON heraushalten
- Paketversion für produktionsnahe Versuche festschreiben
- Einträge mit `safety: write` prüfen, bevor Sie die MCP-Konfiguration weitergeben

## Reporting

Siehe `SECURITY.md` im Repository und die [Sicherheitsrichtlinie](https://github.com/hideyukiMORI/nene-mcp/blob/main/docs/development/security-policy.md) für Implementierende.

Jeder dritte Feldversuch umfasst eine Sicherheitsprüfung (`N % 3 == 0`, wobei `N` die FT-Nummer ist).

## Related

- [Schreib-Tools & Bearer](/howto/write-tools-bearer)
- [Feldversuche](/contributing/field-trials)
