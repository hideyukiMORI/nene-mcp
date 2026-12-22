# Tool-Katalog JSON

NENE2-kompatibles Format für `docs/mcp/tools.json`.

| Feld | Regel |
| --- | --- |
| `name` | Im gesamten Katalog eindeutig (wird seit v0.1.3 erzwungen) |
| `safety` | **Nur `read` oder `write`** (wird beim Laden des Katalogs geprüft; `write` erfordert ein Bearer-Token in der env, **bevor eine HTTP-Anfrage gesendet wird**) |
| `source.path` | Relativer Pfad bevorzugt; wird an die Basis-URL angehängt |

## Pfadparameter

Verwenden Sie `{param}` in `path` und übergeben Sie die Werte in den `tools/call`-Argumenten; nene-mcp fügt jeden Wert URL-kodiert ein. **NeNe-Konvention:** Übernehmen Sie Pfade wie `/todo/item/id_{id}` unverändert aus OpenAPI und ändern Sie sie nicht in `/todo/item/{id}`. Siehe [NeNe-Katalogmuster](/de/howto/neene-catalog-patterns).

## Beispiel

[NeNe-Health-Katalog](/de/howto/health-catalog-example)
