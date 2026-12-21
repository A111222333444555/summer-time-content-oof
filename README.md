# OOF content residualization of naturalistic time decoding (SUMMER, DANDI 001616)

Technical report: **Out-of-fold content residualization of naturalistic time decoding in human single-neuron recordings**.

Author: J Dong (ORCID: 0009-0006-1270-2554)

## Key result
- Raw 20-bin time decoding from SUMMER spike rates: mean accuracy .595 (chance .05; 29 sessions).
- In-sample content residualization is leaky: .066.
- Out-of-fold (RidgeCV) content residualization: .395 -> content explains about one third of the normalised gain; time remains decodable.
- Per-unit time selectivity eta2: .455 -> OOF-residual .294.
- Cell-type (pyramidal vs interneuron) differences: not robust after firing-rate control.

## Contents (repository root)
- `REPORT.md` — technical report (figures linked from this directory)
- `fig1_oof_residualization.png`, `fig2_perunit_eta2.png` — report figures
- `release_bundle.zip` — derived tables (data/), analysis scripts (scripts/), report, figures and release notes (08_release_package.md) with directory structure

## Data and code
DANDI 001616 (SUMMER), version 0.260702.0824. Raw NWB files are not redistributed here. See `08_release_package.md` inside the bundle for reproduction notes.

## License
Text: CC-BY-4.0; derived tables: CC-BY-4.0; code: MIT.

## Links
- Zenodo (concept DOI, all versions): https://doi.org/10.5281/zenodo.25489373
- GitHub: https://github.com/A111222333444555/summer-time-content-oof

## Status
Draft technical report; not peer-reviewed. Release: version 4, 2026-12-21.
