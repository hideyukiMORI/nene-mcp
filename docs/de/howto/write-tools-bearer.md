# Schreib-Tools & Bearer

Katalogeinträge mit `"safety": "write"` erfordern **`NENE_MCP_BEARER_TOKEN`** in der MCP-Server-Umgebung.

## Fail-closed

Ohne Bearer-Token gibt `tools/call` einen JSON-RPC-Fehler zurück und **sendet keine HTTP-Anfrage**:

```text
Write tool "myTool" requires bearer authentication. Set NENE_MCP_BEARER_TOKEN in the MCP server environment.
```

Das verhindert unbemerkte anonyme Schreibzugriffe, wenn ein Betreiber vergisst, die Authentifizierung zu konfigurieren.

## Wohin das Token gehört

| Zulässig | Nicht zulässig |
| --- | --- |
| `env`-Block des MCP-Hosts (Cursor, Claude Desktop) | `tools.json` |
| Betriebssystemumgebung des MCP-Prozesses | Git-Commits |
| Secret-Manager → env zur Laufzeit | Ausgabe von `nene_mcp_about` |

## Token-Quelle

Verwenden Sie das Verfahren, das Ihr **OpenAPI-Security-Schema** definiert:

- **Bearer-/JWT-APIs**: Beziehen Sie das Token über Ihren Auth-Flow
- **NeNe-TODO-Beispiel**: OpenAPI verwendet **`sessionCookie`**, nicht Bearer – siehe [NeNe-Katalogmuster](/de/howto/neene-catalog-patterns) (authentifiziertes TODO über MCP erfordert Bearer-Unterstützung auf dem Host oder eine andere API)
- **Als `write` gekennzeichnete Login-Tools**: nene-mcp verlangt auch bei öffentlicher HTTP-Login-Route ein Bearer-Token in der env; bei cookiebasierten Hosts können Sie während des Bootstraps einen Platzhalterwert setzen, um die Fail-closed-Prüfung zu erfüllen

Ist die Umgebungsvariable gesetzt, leitet nene-mcp das Token bei HTTP-Aufrufen als `Authorization: Bearer …` weiter.

## Zugangsdaten in MCP-Argumenten

Login- oder Schreib-Tools, die Passwörter in den `tools/call`-Argumenten entgegennehmen, legen diese Werte in **MCP-Host-Logs und Agenten-Transkripten** offen. Verwenden Sie reine Entwicklungskonten und committen Sie niemals Secrets in das Katalog-JSON oder in git.

## Geschützte GET (Read-Tools)

Tools mit `safety: read` erfordern in nene-mcp kein Bearer-Token; ist die Umgebungsvariable gesetzt, wird das Token auch bei GET-Anfragen gesendet.

**Bearer-geschütztes GET:** Antwortet die API bei einem Lese-Tool mit **401**, setzen Sie `NENE_MCP_BEARER_TOKEN` trotzdem – nene-mcp blockiert den Aufruf bei fehlendem Token nicht, die Host-API erzwingt die Authentifizierung aber weiterhin. Siehe [Beispiel für eine Bearer-native Bridge](/de/howto/bearer-native-bridge-example).

## Safety-Label vs. HTTP-Methode {#safety-label-vs-http-method}

nene-mcp blockiert Aufrufe nur dann (fail-closed), wenn `safety` im Katalog **nicht** `read` ist. Die Authentifizierung wird **nicht** aus OpenAPI abgeleitet – das Label legt der Betreiber fest.

| Fehler | MCP-Verhalten | Symptom |
| --- | --- | --- |
| `POST` / `PUT` / `PATCH` / `DELETE` ist als `"safety": "read"` gekennzeichnet, die API verlangt aber Bearer | Die HTTP-Anfrage wird **auch ohne** Bearer-Token in der env gesendet | HTTP **401**, `isError: true` – kein Fail-closed über JSON-RPC |
| Dieselbe Route ist als `"safety": "write"` gekennzeichnet | Ohne Bearer in der env vor der HTTP-Anfrage blockiert | JSON-RPC-Fehler: Bearer-Authentifizierung erforderlich |

**Regel:** Richten Sie `safety` bei verändernden Routen danach aus, wie die API die Authentifizierung erzwingt, nicht nach einer fachlichen „Nur-Lese“-Semantik. Verändernde Routen, die Bearer verlangen, sollten `"safety": "write"` verwenden (oder setzen Sie `NENE_MCP_BEARER_TOKEN` auch bei der Kennzeichnung als read – wie bei geschütztem GET).

Dieser Fehler wurde ab Field Trial 262 in adversarialen Prüfungen beobachtet (Befund F-7).

Bei Hosts, die für GET **Session-Cookies** verlangen, reicht Bearer allein nicht aus – siehe [NeNe-Katalogmuster](/de/howto/neene-catalog-patterns).

## Verwandte Themen

- [Sicherheitsmodell](/de/explanation/security-model)
- [Umgebungsvariablen](/de/reference/environment-variables)
- [NeNe-Katalogmuster](/de/howto/neene-catalog-patterns)
