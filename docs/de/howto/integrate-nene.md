# NeNe integrieren

nene-mcp enthält **keinen NeNe-spezifischen Code**. NeNe ist lediglich eine Host-Anwendung, die ein OpenAPI-Dokument und `docs/mcp/tools.json` mitbringt.

## NeNe zuerst starten

Die nene-mcp-Dokumentation setzt eine **laufende NeNe-HTTP-App** voraus. Falls Sie noch keine haben:

1. NeNe klonen: [github.com/hideyukiMORI/NeNe](https://github.com/hideyukiMORI/NeNe)
2. `composer install` im Stammverzeichnis des Projekts
3. App starten – mit Docker (`compose.yaml`) oder dem PHP des Hosts; siehe NeNe `docs/development/docker.md`
4. HTTP prüfen (z. B. `GET /health/index` auf Ihrer Basis-URL)

Dann nene-mcp im **selben Projekt** hinzufügen (oder in einem Bridge-Repository mit Zugriff auf dasselbe `vendor/`):

```bash
composer require hideyukimori/nene-mcp:^0.1
```

## Voraussetzungen

- Lokal laufende NeNe-App (Docker oder Host-PHP)
- PHP **ext-intl** auf dem Host, wenn Sie NeNe ohne Docker betreiben (die NeNe-Docker-Images enthalten es bereits)
- **Absolute Pfade** in der MCP-Host-Konfiguration ([Cursor-Einrichtung](/de/tutorial/cursor-setup))

## Schritte

1. REST-Endpunkte bereitstellen und mit OpenAPI dokumentieren (NeNe-Konvention).
2. `docs/mcp/tools.json` committen – NENE2-kompatibles Format ([Katalog-Referenz](/de/reference/catalog-format)). Als Ausgangspunkt dient das [Health-Katalog-Beispiel](/de/howto/health-catalog-example).
3. MCP-Host mit absoluten Pfaden zu `vendor/bin/nene-mcp` und `tools.json` konfigurieren.
4. Lese-Tools [per Smoke-Test prüfen](/de/howto/catalog-smoke-test), dann Schreib-Tools aktivieren.
5. Für die TODO- und Session-Routen von NeNe die [NeNe-Katalogmuster](/de/howto/neene-catalog-patterns) lesen (Pfadparameter, `URI_ROOT`, Session oder Bearer).

::: warning Absoluter Katalogpfad
`NENE_MCP_TOOLS_JSON` muss ein **absoluter Pfad** sein. Relative Pfade hängen vom Arbeitsverzeichnis des MCP-Prozesses ab – Cursor startet den Prozess möglicherweise in einem Verzeichnis, in dem `docs/mcp/tools.json` nicht gefunden wird.
:::

::: info Einschränkung bei NeNe-Session-Cookies
Das NeNe-Beispiel schützt `/todo/*` mit **Session-Cookies**. nene-mcp ist ein **zustandsloser Bearer-Proxy** – es speichert keine Cookies zwischen MCP-Aufrufen. Health und andere öffentliche Lesezugriffe funktionieren; der Ablauf **Login → Liste → Erstellen** funktioniert dagegen nicht ohne Änderungen an der Authentifizierung des Hosts. Details: [NeNe-Katalogmuster](/de/howto/neene-catalog-patterns).
:::

## Basis-URL (`NENE_MCP_API_BASE_URL`)

Dieser Wert muss der URL entsprechen, unter der NeNe tatsächlich HTTP bereitstellt (einschließlich `URI_ROOT` oder Reverse-Proxy-Präfix). Beispiel: Läuft die App unter `http://localhost:8080/mybiz/…`, setzen Sie `NENE_MCP_API_BASE_URL=http://localhost:8080/mybiz` und behalten Sie Katalogpfade wie `/health/index` bei. Ein falsches Präfix führt zu HTTP 404. Siehe [NeNe-Katalogmuster](/de/howto/neene-catalog-patterns).

## Umgebungs-Aliase

| nene-mcp | NENE2-Alias |
| --- | --- |
| `NENE_MCP_API_BASE_URL` | `NENE2_LOCAL_API_BASE_URL` |
| `NENE_MCP_TOOLS_JSON` | `NENE2_LOCAL_TOOLS_JSON` |

## Lücken beim Bootstrap

Wenn NeNe-Docker oder fehlende PHP-Erweiterungen die Integration blockieren, legen Sie Issues im **NeNe**-Repository an – nene-mcp dokumentiert nur die Bridge.

## Verwandte Themen

- [Andere Plattformen](/de/howto/other-platforms)
- [Ökosystem](/de/integrations/ecosystem)
- [NeNe-Katalogmuster](/de/howto/neene-catalog-patterns)
