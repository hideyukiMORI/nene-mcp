# NeNe-Katalogmuster

Diese Seite beschreibt NeNe-spezifische Konventionen für die Abbildung von `docs/api/openapi.yaml` auf `docs/mcp/tools.json`. nene-mcp enthält keinen NeNe-Code – diese Muster stammen aus der NeNe-Beispiel-REST-API.

## Pfadparameter (`id_{param}`)

NeNe verwendet häufig **Schlüssel-Wert-Pfadsegmente** statt reiner OpenAPI-Segmente der Form `{param}`.

| OpenAPI-Pfad | `path` im Katalog | `tools/call`-Argumente |
| --- | --- | --- |
| `/todo/item/id_{id}` | `/todo/item/id_{id}` | `{ "id": "42" }` → HTTP `/todo/item/id_42` |

nene-mcp ersetzt jedes `{name}`-Token in `path` durch den (URL-kodierten) Argumentwert.

**Häufiger Fehler:** `/todo/item/{id}` aus dem generischen OpenAPI-Stil übernehmen → NeNe liefert **405**, weil die Route `id_{id}` erwartet.

```json
{
  "name": "getTodoById",
  "safety": "read",
  "source": {
    "type": "openapi",
    "operationId": "getTodo",
    "method": "GET",
    "path": "/todo/item/id_{id}"
  },
  "inputSchema": {
    "type": "object",
    "properties": { "id": { "type": "string" } },
    "required": ["id"],
    "additionalProperties": false
  }
}
```

Siehe auch [Tool-Katalog-JSON – Pfadparameter](/reference/catalog-format).

## Basis-URL und `URI_ROOT`

`NENE_MCP_API_BASE_URL` ist der **Origin + optionales Deployment-Präfix**, unter dem NeNe HTTP bereitstellt. Die `path`-Werte des Katalogs werden daran angehängt.

| NeNe-Deployment | `NENE_MCP_API_BASE_URL` | Katalogpfad |
| --- | --- | --- |
| Root (`http://localhost:8080/health/index`) | `http://localhost:8080` | `/health/index` |
| Unterverzeichnis `URI_ROOT=/mybiz/` | `http://localhost:8080/mybiz` | `/health/index` |

**Symptom bei Abweichung:** HTTP **404** bei Health- oder Fach-Tools mit `isError: true` – prüfen Sie `URI_ROOT` von NeNe und das Pfadpräfix des Reverse Proxys (siehe [Deployment-Dokumentation von NeNe](https://github.com/hideyukiMORI/NeNe)).

Setzen Sie das Präfix **nicht** nur in die Katalogpfade, während die Basis-URL auf das Host-Root zeigt, sofern das nicht dem tatsächlichen Routing von NeNe entspricht.

## Authentifizierung per Session-Cookie (Beispielmodul TODO)

Die OpenAPI-Beschreibung von NeNe deklariert für `/todo/*` und die Folgeaufrufe nach `/session/login` **`sessionCookie`** – nicht Bearer.

nene-mcp verhält sich derzeit so:

- Sendet **`Authorization: Bearer …`**, wenn `NENE_MCP_BEARER_TOKEN` gesetzt ist
- Speichert `Set-Cookie` **nicht** zwischen MCP-`tools/call`-Anfragen (zustandsloses HTTP)

Ein allein aus der Dokumentation abgeleiteter Ablauf **login → listTodos → createTodo** funktioniert daher mit dem **unveränderten NeNe-Beispiel** über MCP allein nicht durchgängig: `sessionLogin` liefert zwar möglicherweise 200, aber der nächste Aufruf hat kein Session-Cookie.

| Ziel | Praktisches Vorgehen |
| --- | --- |
| Health / öffentliche Lesezugriffe | Funktioniert mit MCP wie dokumentiert |
| NeNe-TODO-Modul über MCP | Bearer-kompatible Authentifizierung in NeNe ergänzen oder einen Host bzw. eine API verwenden, die für Bearer-Tokens ausgelegt ist |
| Eigene Bridge | Außerhalb des Umfangs von nene-mcp, sofern nicht ein ADR eine optionale Cookie-Speicherung einführt |

Dies ist eine Einschränkung des **Authentifizierungsmodells des Hosts**, kein Fehler im Katalog-JSON.

## CSRF bei Schreibzugriffen auf NeNe (`X-CSRF-Token`)

Die **POST/PUT/DELETE**-Routen von NeNe TODO deklarieren in OpenAPI die Security-Anforderung **`csrfToken`**. Nach dem Login gibt die API `Data.csrfToken` zurück und erwartet bei verändernden Anfragen zusammen mit dem Session-Cookie diesen Header:

```http
X-CSRF-Token: <token from login>
```

**Beobachtet (FT215):** `POST /todo/index` mit Session-Cookie, aber **ohne** `X-CSRF-Token` → `CSRF-TOKEN-INVALID`. Mit dem Header ist die Anfrage erfolgreich.

nene-mcp verhält sich derzeit so:

- Sendet **nur** `Authorization: Bearer …` (optional) und `Content-Type` – **keine** Unterstützung für den Header `X-CSRF-Token`
- Überträgt Felder der Login-Antwort **nicht** in HTTP-Header der Folgeanfragen
- Das Katalog-JSON hat kein Feld für Header einzelner Anfragen

Selbst wenn Session-Cookies gespeichert würden, **würden NeNe-Schreib-Tools über MCP also weiterhin an der CSRF-Prüfung scheitern**, sofern nicht der Host reine Bearer-Schreibzugriffe ergänzt oder nene-mcp eine Header-/Cookie-Weitergabe erhält (außerhalb des Umfangs, sofern nicht ein ADR sie einführt).

| Schritt | NeNe-Browser-App | nene-mcp |
| --- | --- | --- |
| Login | Setzt Cookie + speichert CSRF-Token | `sessionLogin` liefert möglicherweise `csrfToken`, aber nur im Body der Tool-Antwort |
| Todo erstellen | Cookie + `X-CSRF-Token` | Kein Cookie-Speicher, kein CSRF-Header → **schlägt fehl** |

Zur optionalen Bearer-Authentifizierung für Agenten siehe [NeNe #380](https://github.com/hideyukiMORI/NeNe/issues/380).

## Schreib-Tools und Login-Bootstrap

Tools mit `"safety": "write"` verlangen `NENE_MCP_BEARER_TOKEN` in der env des MCP-Prozesses; fehlt das Token, werden sie blockiert, **bevor eine HTTP-Anfrage gesendet wird** (fail-closed).

`/session/login` von NeNe akzeptiert POST ohne Authentifizierung, nene-mcp blockiert das Login-Tool aus dem Katalog jedoch trotzdem, wenn in der env kein Bearer-Token gesetzt ist. Bei Hosts, deren Login öffentlich ist und deren Login-Endpunkt Bearer-Tokens ignoriert, können Betreiber ein **Platzhalter**-Token setzen, um die Fail-closed-Prüfung zu erfüllen.

**Zugangsdaten in MCP-Argumenten:** `user_id` / `user_pass` in `tools/call` erscheinen in Agenten-Transkripten und Host-Logs. Verwenden Sie in der Entwicklung bevorzugt Testkonten aus der env und committen Sie niemals Secrets.

## Verwandte Themen

- [NeNe integrieren](/howto/integrate-nene)
- [Schreib-Tools & Bearer](/howto/write-tools-bearer)
- [Beispiel für einen NeNe-Health-Katalog](/howto/health-catalog-example)
