# NeNe catalog patterns

NeNe-spezifische Konventionen für die Abbildung von `docs/api/openapi.yaml` auf `docs/mcp/tools.json`. nene-mcp enthält keinen NeNe-Code – diese Muster stammen aus der NeNe-Beispiel-REST-API.

## Path parameters (`id_{param}`)

NeNe verwendet häufig **Schlüssel-Wert-Pfadsegmente** und nicht nur OpenAPI-Templates der Form `{param}`.

| OpenAPI path | Catalog `path` | `tools/call` arguments |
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

Siehe auch [Tool-Katalog JSON – Pfadparameter](/reference/catalog-format).

## Base URL and `URI_ROOT`

`NENE_MCP_API_BASE_URL` ist der **Origin + optionales Deployment-Präfix**, unter dem NeNe HTTP bereitstellt. Die `path`-Werte des Katalogs werden daran angehängt.

| NeNe deployment | `NENE_MCP_API_BASE_URL` | Catalog path |
| --- | --- | --- |
| Root (`http://localhost:8080/health/index`) | `http://localhost:8080` | `/health/index` |
| Subdirectory `URI_ROOT=/mybiz/` | `http://localhost:8080/mybiz` | `/health/index` |

**Symptom bei Abweichung:** HTTP **404** bei Health- oder Fach-Tools mit `isError: true` – prüfen Sie `URI_ROOT` von NeNe und das Pfadpräfix des Reverse Proxys in der [Deployment-Dokumentation von NeNe](https://github.com/hideyukiMORI/NeNe).

Setzen Sie das Präfix **nicht** nur in die Katalogpfade, während die Basis-URL auf das Host-Root zeigt (oder umgekehrt), sofern das nicht dem tatsächlichen Routing von NeNe entspricht.

## Session cookie auth (sample TODO module)

Die OpenAPI-Beschreibung von NeNe deklariert für `/todo/*` und die Folgeaufrufe nach `/session/login` **`sessionCookie`** – nicht Bearer.

nene-mcp verhält sich derzeit so:

- Sendet **`Authorization: Bearer …`**, wenn `NENE_MCP_BEARER_TOKEN` gesetzt ist
- Speichert `Set-Cookie` **nicht** zwischen MCP-`tools/call`-Anfragen (zustandsloses HTTP)

Ein allein aus der Dokumentation abgeleiteter Ablauf **login → listTodos → createTodo** funktioniert daher mit dem **unveränderten NeNe-Beispiel** über MCP allein nicht durchgängig: `sessionLogin` liefert zwar möglicherweise 200, aber der nächste Aufruf hat kein Session-Cookie.

| Goal | Practical approach |
| --- | --- |
| Health / public reads | Funktioniert mit MCP wie dokumentiert |
| NeNe TODO module over MCP | Bearer-kompatible Authentifizierung in NeNe ergänzen oder einen Host bzw. eine API verwenden, die für Bearer-Tokens ausgelegt ist |
| Custom bridge | Außerhalb des Umfangs von nene-mcp, sofern nicht ein ADR eine optionale Cookie-Speicherung einführt |

Dies ist eine Einschränkung des **Authentifizierungsmodells des Hosts**, kein Fehler im Katalog-JSON.

## CSRF on NeNe writes (`X-CSRF-Token`)

Die **POST/PUT/DELETE**-Routen von NeNe TODO verlangen den beim Login erhaltenen **`X-CSRF-Token`** sowie das Session-Cookie. nene-mcp sendet keine CSRF-Header. Siehe [NeNe #380](https://github.com/hideyukiMORI/NeNe/issues/380).

## Write tools and login bootstrap

Tools mit `"safety": "write"` verlangen `NENE_MCP_BEARER_TOKEN` in der env des MCP-Prozesses, **bevor HTTP gesendet wird** (fail-closed).

`/session/login` von NeNe akzeptiert POST ohne Authentifizierung, nene-mcp blockiert das Login-Tool aus dem Katalog ohne Bearer in der env jedoch trotzdem. Betreiber können ein **Platzhalter**-Token setzen, um die Fail-closed-Prüfung zu erfüllen, während der HTTP-Login-Endpunkt Bearer ignoriert – nur bei Hosts mit öffentlichem Login.

**Zugangsdaten in MCP-Argumenten:** `user_id` / `user_pass` in `tools/call` erscheinen in Agenten-Transkripten und Host-Logs. Verwenden Sie in der Entwicklung bevorzugt Testkonten aus der env und committen Sie niemals Secrets.

## Related

- [Integrate with NeNe](/howto/integrate-nene)
- [Write tools & Bearer](/howto/write-tools-bearer)
- [NeNe health catalog example](/howto/health-catalog-example)
