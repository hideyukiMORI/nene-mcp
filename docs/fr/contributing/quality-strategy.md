# Quality strategy

Les essais sur le terrain sont l'un des **instruments de qualité**. L'objectif est d'améliorer la qualité et l'assurance du produit, et non d'aligner des FT ou des compteurs d'automatisation au vert.

## Instruments

| Instrument | Output |
| --- | --- |
| Rapport de FT individuel | `docs/field-trials/YYYY-MM-field-trial-{N}.md` |
| GitHub Issue | Point de friction exploitable |
| PHPUnit + CI | Filet de sécurité contre les régressions |
| `tools/ft-runner.sh` | Test de fumée reproductible |

## FT complete means

- Rapport fusionné
- Tableau des frictions rempli ; section sécurité lorsque `N % 3 == 0`
- Issues exploitables closes ou reportées dans `follow-ups.md`
- Tests ajoutés lorsqu'un comportement ne doit pas régresser

## Source of truth

Document complet : `docs/field-trials/quality-strategy.md` dans le dépôt.

## Contributing

Voir `docs/CONTRIBUTING.md` et `docs/workflow.md` pour le flux de travail piloté par les Issues et les Conventional Commits.
