# Quality strategy

Feldversuche sind eines der **Qualitätsinstrumente**. Ziel sind eine bessere Produktqualität und Qualitätssicherung – nicht bloß FT-Zahlen oder grüne Automatisierungszähler.

## Instruments

| Instrument | Output |
| --- | --- |
| Einzelner FT-Bericht | `docs/field-trials/YYYY-MM-field-trial-{N}.md` |
| GitHub Issue | Umsetzbare Reibungspunkte |
| PHPUnit + CI | Sicherheitsnetz gegen Regressionen |
| `tools/ft-runner.sh` | Wiederholbarer Smoke-Test |

## FT complete means

- Bericht gemergt
- Reibungstabelle ausgefüllt; Sicherheitsabschnitt, wenn `N % 3 == 0`
- Umsetzbare Issues geschlossen oder in `follow-ups.md` zurückgestellt
- Tests ergänzt, wo sich das Verhalten nicht verschlechtern darf

## Source of truth

Vollständiges Dokument: `docs/field-trials/quality-strategy.md` im Repository.

## Contributing

Den Issue-gesteuerten Workflow und Conventional Commits beschreiben `docs/CONTRIBUTING.md` und `docs/workflow.md`.
