# Quality strategy

Feldversuche sind eines der **Qualitätsinstrumente**. Ziel sind eine bessere Produktqualität und Qualitätssicherung – nicht bloß eine hohe Zahl von Feldversuchen (FT) oder eine fehlerfrei durchlaufende Automatisierung.

## Instruments

| Instrument | Ergebnis |
| --- | --- |
| Einzelner FT-Bericht | `docs/field-trials/YYYY-MM-field-trial-{N}.md` |
| GitHub-Issue | Reibungspunkte mit konkretem Handlungsbedarf |
| PHPUnit + CI | Sicherheitsnetz gegen Regressionen |
| `tools/ft-runner.sh` | Wiederholbarer Smoke-Test |

## FT complete means

- Bericht gemergt
- Reibungstabelle ausgefüllt; Sicherheitsabschnitt enthalten, wenn `N % 3 == 0` (`N` ist die FT-Nummer)
- Umsetzbare Issues geschlossen oder in der privaten Datei `follow-ups.md` als zurückgestellt vermerkt
- Tests ergänzt, wo beim Verhalten keine Regressionen auftreten dürfen

## Source of truth

Vollständiges Dokument: `docs/field-trials/quality-strategy.md` im Repository.

## Contributing

Informationen zum Issue-gesteuerten Workflow und zu Conventional Commits finden Sie in `docs/CONTRIBUTING.md` und `docs/workflow.md`.
