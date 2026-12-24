# pizza 1.1.0

Released on 2026-12-24 with OntoBoard 1.160.0, built by OntoBoard's own engine (ODK v1.6.1's Makefile, ROBOT 1.9.8, inside Protégé).

## What it is

| | |
|---|---|
| Classes | 39 |
| Object properties | 11 |
| Data properties | 1 |
| Annotation properties | 11 |
| Individuals | 36 |
| Logical axioms, imports included | 174 |
| Expressivity | RRESTRCCINTUNIVRESTREH+OIN(D) |
| In OWL 2 DL | yes |

## How it was checked

- **Reasoner:** HermiT finds the ontology, with its imports, consistent, and every class can have members (under a second).
- **Quality report** (`src/ontology/reports/pizza-edit.owl-obo-report.tsv`): 0 errors, 0 warnings, 2 infos.
  - INFO missing_superclass: 2
- **OWL 2 DL profile:** OWL 2 DL Profile Report: [Ontology and imports closure in profile]
- **ODK's checks:** passed - a release stops at the first that fails.

## What changed since 1.0.0

2 added, 5 redefined (401 axioms to 408).

## What it imports

- **Imports refreshed:** no - the modules as they were.

| Import | Version |
|---|---|
| https://ebrahimnorouzi.github.io/pizza-ontology/pizza/imports/classification_import.owl | none given |
| https://ebrahimnorouzi.github.io/pizza-ontology/pizza/imports/componency_import.owl | none given |
| https://ebrahimnorouzi.github.io/pizza-ontology/pizza/imports/price_import.owl | none given |
