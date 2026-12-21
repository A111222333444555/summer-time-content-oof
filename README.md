# OOF content residualization of naturalistic time decoding (SUMMER, DANDI 001616)

Technical report + code/data for: **Out-of-fold content residualization of naturalistic time decoding in human single-neuron recordings**.

Author: J Dong (ORCID: 0009-0006-1270-2554)

## Key result
- Raw 20-bin time decoding from SUMMER spike rates: mean accuracy .595 (chance .05; 29 sessions).
- In-sample content residualization is leaky: .066.
- Out-of-fold (RidgeCV) content residualization: .395 -> content explains about one third of the normalised gain; time remains decodable.
- Per-unit time selectivity eta2: .455 -> OOF-residual .294.
- Cell-type (pyramidal vs interneuron) differences: not robust after firing-rate control.

## Contents
- `REPORT.md` = main report; figures at root
- `figures/` fig1, fig2
- `data/` derived tables + official_numbers.json
- `scripts/` stage4 + stage5 analysis scripts (also in original names)
- `08_release_package.md` release notes

## Data
DANDI 001616 (SUMMER), version 0.260702.0824. Raw NWB files are not redistributed here.

## License
Text/code: MIT for scripts; report/tables CC-BY-4.0.

## Status
Published on Zenodo: https://doi.org/10.5281/zenodo.25489374

Draft technical report; not peer-reviewed.
