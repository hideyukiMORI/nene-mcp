# Sicherheitsmodell

nene-mcp geht davon aus, dass es als **MCP-Bridge für die lokale Entwicklung** zu einer vertrauenswürdigen Basis-URL eingesetzt wird. Das Bedrohungsmodell konzentriert sich auf Fehlkonfigurationen und Katalogfehler.

Zu den **Grenzen des kommerziellen Einsatzes** (Entwicklerwerkzeug oder Produktions-Gateway) siehe [Kommerzielle Nutzung und Einsatzbereich in der Produktion](/explanation/commercial-use-and-scope).

## Standardverhalten

| Schutzmaßnahme | Verhalten |
| --- | --- |
| Schreib-Tools | Fail-closed ohne `NENE_MCP_BEARER_TOKEN` |
| HTTP-Redirects | Deaktiviert (`follow_location = 0`) – verhindert SSRF auf interne Hosts über Redirects |
| Doppelte Tool-Namen | Werden beim Laden des Katalogs abgelehnt (v0.1.3+) |
| Ungültiger `safety`-Wert | Wird beim Laden des Katalogs abgelehnt – muss `read` oder `write` sein (v0.1.7+) |
| Secrets | Bearer nur in der env; niemals im Katalog oder in `nene_mcp_about` |
| HTTP-Log auf stderr | Opt-in (`NENE_MCP_LOG=stderr`); nur Methode/Pfad/Status/Dauer – kein Bearer und keine Bodys |
| JSON-RPC-Fehler | Sichere Meldungen; keine Stack-Traces auf stdout |

## Überlegungen zu SSRF

- Katalogpfade werden an die konfigurierte Basis-URL angehängt
- Absolute URLs in Katalogpfaden erzeugen fehlerhafte Anfragen an den Basis-Host – keine Abrufe von beliebigen Hosts
- Das Folgen von Redirects wurde nach einem Befund in Field Trial 3 (FT3) deaktiviert

## Pflichten des Betreibers

- Bearer-Tokens aus git und dem Katalog-JSON heraushalten
- Paketversion für produktionsnahe Versuche festschreiben
- Einträge mit `safety: write` prüfen, bevor Sie die MCP-Konfiguration weitergeben
- `nene_mcp_about` kann `catalogPath` (Dateisystempfad zu `tools.json`) enthalten, um Betreibern das Debugging zu erleichtern – kein Secret; lassen Sie den Katalogpfad in weitergegebenen MCP-Konfigurationen jedoch weg, wenn die Offenlegung des Pfads problematisch ist
- `safety` auf HTTP-Methode + OpenAPI-Authentifizierung abstimmen – ein Bearer-geschütztes POST nicht als `read` kennzeichnen ([write-tools-bearer](/howto/write-tools-bearer#safety-label-vs-http-method))

## Sicherheitslücken melden

Siehe `SECURITY.md` im Repository; Implementierende sollten außerdem die [Sicherheitsrichtlinie](https://github.com/hideyukiMORI/nene-mcp/blob/main/docs/development/security-policy.md) lesen.

Jeder dritte Field Trial umfasst eine Sicherheitsprüfung (`N % 3 == 0`, wobei `N` die FT-Nummer ist).

## Verwandte Themen

- [Schreib-Tools & Bearer](/howto/write-tools-bearer)
- [Field Trials](/contributing/field-trials)
