# nene-mcp Documentation

Documentation index for the NeNe ecosystem MCP bridge and generic HTTP app integration.

## Start Here

| Document | Contents |
| --- | --- |
| [`project.md`](project.md) | Project purpose, NeNe relationship, architecture |
| [`../README.md`](../README.md) | Install, environment variables, minimal Cursor setup |
| [`integration/README.md`](integration/README.md) | Integration patterns |

## Integration

| Document | Contents |
| --- | --- |
| [`integration/nene.md`](integration/nene.md) | Add nene-mcp to NeNe via Composer |
| [`integration/other-platforms.md`](integration/other-platforms.md) | Other frameworks, vanilla PHP, other languages |
| [`example-ne-health-catalog.md`](example-ne-health-catalog.md) | Minimal NeNe health `tools.json` |

## Development

| Document | Contents |
| --- | --- |
| [`workflow.md`](workflow.md) | Issue-driven workflow |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | Contribution guide |
| [`development/coding-standards.md`](development/coding-standards.md) | PHP / MCP architecture rules |
| [`development/language-policy.md`](development/language-policy.md) | Language policy (English source, translated user docs) |
| [`development/quality-tools.md`](development/quality-tools.md) | PHPUnit, PHPStan, CS-Fixer |
| [`development/security-policy.md`](development/security-policy.md) | Security rules for implementers |
| [`development/self-review.md`](development/self-review.md) | Checklist policy |
| [`development/commit-conventions.md`](development/commit-conventions.md) | Conventional Commits |
| [`development/adr.md`](development/adr.md) | ADR policy |
| [`development/release-policy.md`](development/release-policy.md) | Versioning, tags, Packagist timing |
| [`development/release-checklist.md`](development/release-checklist.md) | Pre-tag checklist |
| [`development/release-v0.1.0-prep.md`](development/release-v0.1.0-prep.md) | First tag candidate |
| [`development/packagist-setup.md`](development/packagist-setup.md) | Packagist publication (G1) |
| [`review/README.md`](review/README.md) | Self-review checklists |
| [`adr/README.md`](adr/README.md) | ADR index |
| [`todo/current.md`](todo/current.md) | Short-lived TODO summary |

## Field Trials

| Document | Contents |
| --- | --- |
| `nene-origin/internal-docs/mcp/field-trials/README.md` (private) | Field Trial (FT) methodology (inherited from NeNe / NENE2 / nene2-python) |
| `nene-origin/internal-docs/mcp/field-trials/schedule.md` (private) | Long-horizon FT plan (FT2–FT18) |
| `nene-origin/internal-docs/mcp/field-trials/follow-ups.md` (private) | Deferred FT findings |
| [`templates/field-trial-report.md`](templates/field-trial-report.md) | Report skeleton |
| [`review/field-trial-report.md`](review/field-trial-report.md) | Pre-commit checklist for reports |

## AI / Cursor

| Path | Contents |
| --- | --- |
| [`../AGENTS.md`](../AGENTS.md) | Required reading for agents |
| [`.cursor/rules/`](../.cursor/rules/) | Persistent Cursor rules (project context) |

## NeNe references (external)

nene-mcp does not ship any NeNe-specific code. For NeNe conventions and OpenAPI policy, see the NeNe repository.

| NeNe document | Use |
| --- | --- |
| `docs/project.md` | Framework philosophy, routing |
| `docs/api/README.md` | OpenAPI policy |
| `docs/tutorials/building-a-service.md` | Adding REST endpoints |
| `AGENTS.md` | NeNe agent rules |

## Source of Truth

GitHub Issues and PRs are the source of truth for active work.  
Update docs when purpose, integration steps, or configuration change.
