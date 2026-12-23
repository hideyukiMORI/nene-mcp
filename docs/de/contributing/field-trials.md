# Field Trials

nene-mcp übernimmt die **Methodik der Field Trials (Field Trials, FT)** von NeNe, NENE2 und nene2-python.

## Zweck

Field Trials sind kleine, zeitlich begrenzte Integrationsübungen, die in einer frisch eingerichteten Umgebung beginnen. Jeder Reibungspunkt wird zu einem GitHub-Issue, das Änderungen am Paket oder an der Dokumentation anstößt.

**Ziel:** die Produktqualität erhöhen – nicht die Testanwendung ausliefern.

## Qualität zuerst (FT9+)

- **Ein FT → eine Berichtsdatei**
- Die Automatisierung (`ft-runner.sh`) ergänzt die FTs, ersetzt aber keine Einzelberichte
- PHPUnit + CI fangen Regressionen zwischen den Versuchen ab

## Für Mitwirkende

Die vollständige Methodik und die Zeitpläne liegen im privaten Mirror; die Berichtsvorlage liegt in diesem Repository:

- privat: `nene-origin/internal-docs/mcp/field-trials/README.md`
- privat: `nene-origin/internal-docs/mcp/field-trials/quality-strategy.md`
- `docs/templates/field-trial-report.md`

## Status

Die Einzelberichte zu FT1–FT779 liegen im privaten Mirror. Den Index zu FT10–FT200 finden Sie in der privaten Datei `nene-origin/internal-docs/mcp/field-trials/index-ft10-200.md`.

## Automatisierung lokal ausführen

```bash
tools/ft-individual.sh 42
tools/ft-range.sh 10 20
tools/ft-runner.sh smoke /path/to/tools.json
```
