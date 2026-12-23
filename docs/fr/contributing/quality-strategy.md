# Stratégie qualité

Les Field Trials sont l'un des **instruments de qualité**. L'objectif est d'améliorer la qualité du produit et l'assurance qualité, et pas seulement d'accumuler les FT ou d'avoir une automatisation au vert.

## Instruments

| Instrument | Sortie   |
| --- | --- |
| Rapport de FT individuel | `docs/field-trials/YYYY-MM-field-trial-{N}.md` |
| GitHub Issue | Point de friction à traiter |
| PHPUnit + CI | Filet de sécurité contre les régressions |
| `tools/ft-runner.sh` | Smoke test reproductible |

## Quand un FT est-il terminé ?

- Rapport fusionné
- Tableau des frictions rempli ; section sécurité incluse lorsque `N % 3 == 0` (N étant le numéro du FT)
- Issues à traiter closes ou reportées dans le fichier privé `follow-ups.md`
- Tests ajoutés lorsqu'un comportement ne doit pas régresser

## Source de vérité

Document complet : `docs/field-trials/quality-strategy.md` dans le dépôt.

## Contribuer

Voir `docs/CONTRIBUTING.md` et `docs/workflow.md` pour le workflow piloté par les Issues et pour les Conventional Commits.
