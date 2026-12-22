# Field trials

nene-mcp übernimmt die **Field-Trial-Methodik (FT)** von NeNe, NENE2 und nene2-python.

## Purpose

Kleine, zeitlich begrenzte Integrationsübungen auf einem frischen Setup. Jeder Reibungspunkt wird zu einem GitHub-Issue, das Änderungen am Paket oder an der Dokumentation anstößt.

**Ziel:** die Produktqualität erhöhen – nicht die Testanwendung ausliefern.

## Quality-first (FT9+)

- **Ein FT → eine Berichtsdatei**
- Die Automatisierung (`ft-runner.sh`) ergänzt die FTs, ersetzt aber keine Einzelberichte
- PHPUnit + CI fangen Regressionen zwischen den Versuchen ab

## For contributors

Die vollständige Methodik, Zeitpläne und Berichtsvorlagen liegen im Repository:

- `docs/field-trials/README.md`
- `docs/field-trials/quality-strategy.md`
- `docs/templates/field-trial-report.md`

## Status

Die Einzelberichte FT1–FT200 liegen im Repository. Den Index zu FT10–FT200 finden Sie in `docs/field-trials/index-ft10-200.md`.

## Run automation locally

```bash
tools/ft-individual.sh 42
tools/ft-range.sh 10 20
tools/ft-runner.sh smoke /path/to/tools.json
```
