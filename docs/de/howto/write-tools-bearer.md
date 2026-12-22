# Schreib-Tools & Bearer

Katalogeinträge mit `"safety": "write"` erfordern **`NENE_MCP_BEARER_TOKEN`** in der MCP-Server-Umgebung.

## Fail-closed

Ohne Bearer-Token gibt `tools/call` einen JSON-RPC-Fehler zurück und **sendet keine HTTP-Anfrage**.

## Token-Quelle

- **Bearer-/JWT-APIs**: Beziehen Sie das Token über Ihren Auth-Flow
- **NeNe TODO-Beispiel**: OpenAPI verwendet **`sessionCookie`**, nicht Bearer – siehe [NeNe-Katalogmuster](/de/howto/neene-catalog-patterns)
- **Als `write` gekennzeichnete Login-Tools**: nene-mcp verlangt auch bei öffentlicher Login-Route ein Bearer-Token in der env; setzen Sie ggf. ein **Platzhalter-Token**, um die Fail-closed-Prüfung zu erfüllen

## Geschützte GET (Read-Tools)

Tools mit `safety: read` erfordern in nene-mcp kein Bearer-Token. Ihre API kann GET-Anfragen jedoch per Bearer schützen und antwortet dann ohne Token mit **401**. Setzen Sie in diesem Fall `NENE_MCP_BEARER_TOKEN`. Siehe [Beispiel für eine Bearer-native Bridge](/de/howto/bearer-native-bridge-example).

## Safety-Label vs HTTP-Methode

nene-mcp blockiert Aufrufe nur dann (fail-closed), wenn `safety` im Katalog **nicht** `read` ist; die Authentifizierung wird nicht aus OpenAPI abgeleitet. Ist ein Bearer-geschütztes **POST** als `"safety": "read"` gekennzeichnet, wird die HTTP-Anfrage auch ohne Bearer-Token in der env gesendet, und die API antwortet mit **401** (kein JSON-RPC-Fehler). Verwenden Sie für verändernde Routen, die Bearer verlangen, **`write`**. Siehe [Schreib-Tools](/de/howto/write-tools-bearer).

Bei Hosts, die für GET **Session-Cookies** verlangen, reicht Bearer allein nicht aus – siehe [NeNe-Katalogmuster](/de/howto/neene-catalog-patterns).

## Weiter

- [Sicherheitsmodell](/de/explanation/security-model)
- [Umgebungsvariablen](/de/reference/environment-variables)
