# Field Trials

nene-mcp hérite sa méthodologie **Field Trial (FT)** de NeNe, NENE2 et nene2-python.

## Objectif

Les Field Trials sont de petits exercices d'intégration à durée limitée, menés à partir d'une installation vierge. Chaque point de friction devient une Issue GitHub qui entraîne des changements dans le paquet ou la documentation.

**Objectif :** améliorer la qualité du produit, et non livrer l'application d'essai.

## La qualité d'abord (FT9+)

- **Un FT → un fichier de rapport**
- L'automatisation (`ft-runner.sh`) complète les FT sans remplacer les rapports individuels
- PHPUnit + CI détectent les régressions entre les Field Trials

## Pour les contributeurs

La méthodologie complète et les calendriers se trouvent dans le miroir privé ; le modèle de rapport reste dans ce dépôt :

- fichier privé `nene-origin/internal-docs/mcp/field-trials/README.md`
- fichier privé `nene-origin/internal-docs/mcp/field-trials/quality-strategy.md`
- `docs/templates/field-trial-report.md`

## Statut

Les rapports individuels FT1–FT779 se trouvent dans le miroir privé. Pour l'index FT10–FT200, voir le fichier privé `nene-origin/internal-docs/mcp/field-trials/index-ft10-200.md`.

## Exécuter l'automatisation en local

```bash
tools/ft-individual.sh 42
tools/ft-range.sh 10 20
tools/ft-runner.sh smoke /path/to/tools.json
```
