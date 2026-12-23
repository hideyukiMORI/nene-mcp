# Quality strategy

Field Trials are one **quality instrument**. The goal is better product quality and assurance — not just a high FT count or passing automation.

## Instruments

| Instrument | Output |
| --- | --- |
| Individual FT report | private `nene-origin/internal-docs/mcp/field-trials/YYYY-MM-field-trial-{N}.md` |
| GitHub Issue | Actionable friction |
| PHPUnit + CI | Regression safety net |
| `tools/ft-runner.sh` | Repeatable smoke tests |

## FT complete means

- Report merged
- Friction table filled in; security section included when `N % 3 == 0` (`N` is the FT number)
- Actionable Issues closed or deferred in the private `nene-origin/internal-docs/mcp/field-trials/follow-ups.md`
- Tests added when behavior must not regress

## Source of truth

Full document: private `nene-origin/internal-docs/mcp/field-trials/quality-strategy.md`.

## Contributing

See `docs/CONTRIBUTING.md` and `docs/workflow.md` for the Issue-driven workflow and Conventional Commits.
