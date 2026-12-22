# Field trials

nene-mcp hérite sa méthodologie d'essais sur le terrain (**Field Trial, FT**) de NeNe, NENE2 et nene2-python.

## Purpose

Les essais sur le terrain sont de petits exercices d'intégration à durée limitée, menés à partir d'une installation vierge. Chaque point de friction devient une Issue GitHub qui entraîne des changements dans le paquet ou la documentation.

**Objectif :** améliorer la qualité du produit, et non livrer l'application d'essai.

## Quality-first (FT9+)

- **Un FT → un fichier de rapport**
- L'automatisation (`ft-runner.sh`) complète les FT sans remplacer les rapports individuels
- PHPUnit + CI détectent les régressions entre les essais

## For contributors

La méthodologie complète et les calendriers se trouvent dans le miroir privé ; le modèle de rapport reste dans ce dépôt :

- `docs/field-trials/README.md`
- `docs/field-trials/quality-strategy.md`
- `docs/templates/field-trial-report.md`

## Status

Les rapports individuels FT1–FT200 se trouvent dans le miroir privé. Voir `docs/field-trials/index-ft10-200.md` pour l'index FT10–FT200.

## Run automation locally

```bash
tools/ft-individual.sh 42
tools/ft-range.sh 10 20
tools/ft-runner.sh smoke /path/to/tools.json
```
