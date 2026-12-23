# Field Trials

nene-mcp inherits its **Field Trial (FT)** methodology from NeNe, NENE2, and nene2-python.

## Purpose

Field Trials are small, time-boxed integration exercises that start from a fresh setup. Every friction point becomes a GitHub Issue that drives package or documentation changes.

**Goal:** raise product quality — not ship the trial app.

## Quality-first (FT9+)

- **One FT → one report file**
- Automation (`ft-runner.sh`) supplements FTs but does not replace individual reports
- PHPUnit + CI catch regressions between trials

## For contributors

The full methodology and schedules live in the private mirror; the report template stays in this repo:

- private `nene-origin/internal-docs/mcp/field-trials/README.md`
- private `nene-origin/internal-docs/mcp/field-trials/quality-strategy.md`
- `docs/templates/field-trial-report.md`

## Status

Individual reports for FT1–FT779 live in the private mirror. For the FT10–FT200 index, see the private file `nene-origin/internal-docs/mcp/field-trials/index-ft10-200.md`.

## Run automation locally

```bash
tools/ft-individual.sh 42
tools/ft-range.sh 10 20
tools/ft-runner.sh smoke /path/to/tools.json
```
