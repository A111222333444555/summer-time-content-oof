# Out-of-fold content residualization of naturalistic time decoding in human single-neuron recordings

*Technical report (draft) — 2026-12-21 — DeepSeek Harness / LinkStar research notes*

Author: J Dong · ORCID: 0009-0006-1270-2554 · Independent researcher

## Summary

Human single-neuron recordings during an 83-minute movie (DANDI 001616, SUMMER; 29 patients, 2,286 units) appear to encode elapsed movie time: a 20-bin time decoder from spike rates reaches 59.5% accuracy against a 5% chance level. However, movie time and movie content are strongly correlated. An earlier analysis that residualised neural activity on 53 annotation-derived content indicators in-sample reduced the accuracy to 6.6%, suggesting the time signal was entirely content. We show that this in-sample residualization is leaky and overestimates content's explanatory power. In an out-of-fold (OOF) procedure, content is regressed out using a Ridge model fitted only on training folds (alpha chosen by training-only cross-validation). Time decoding then remains at 39.5% (chance 5%), i.e. content explains roughly one third of the normalized gain, not all. Per-unit time selectivity drops from eta-squared .455 to .294 OOF. Cell-type differences (pyramidal vs interneuron) were not robust after firing-rate control. The robust statement is: naturalistic time decoding in SUMMER is at most partly explained by semantic content; a substantial time-related signal survives OOF content control.

## 1. Data

- DANDI 001616 (SUMMER), version 0.260702.0824: 29 sessions from 29 patients watching the 83-minute movie (500) Days of Summer; single-unit activity from the medial temporal lobe.
- Units: 2,286 total (1,096 multi-unit, 1,087 putative pyramidal, 91 putative interneuron, 12 negative-peak); 1,190 labelled single units.
- Per-session cell type: spike peak-to-trough width threshold 0.65 ms as provided in the NWB file; brain region labels are EC, AH, PH, A, etc.
- 53 semantic annotation labels (occupancy/indicator functions at 125,743 video frames) and patient-aligned annotation times.

## 2. Methods

### Time binning and decoding
- For each session, spike times are divided by 1000 (to seconds); time range is the first-to-last spike of the session.
- Time is split into 20 equal bins; each bin into 5 sub-windows -> 100 samples per session (20 classes x 5). Features are per-unit firing rates within each sub-window.
- Classifier: StandardScaler + multinomial logistic regression, 5-fold stratified CV (shuffle, seed 0). Chance = 0.05.
- Permutation test: 100 label shuffles per session.

### Content indicators and alignment
- 53-dim content indicators were averaged over each sub-window using annotations_patient_aligned and annotations_base linked by label-sequence alignment (SequenceMatcher; 1541 blocks, 10,368 anchors for sample session).
- Patient-aligned annotation times were converted to seconds (/1000) and linearly interpolated to movie time; indicator values were averaged over corresponding movie-frame ranges.

### In-sample vs out-of-fold (OOF) content residualization
- In-sample (leaky): fit X ~ [1, 53 content indicators] on all 100 samples of a session (OLS), take residuals, decode time from residuals.
- OOF: in each of the 5 CV folds, fit a Ridge regression from content indicators to the neural feature matrix on training folds (alpha chosen by RidgeCV, candidates 0.1–1000), subtract its prediction from the test fold's neural features, then fit the logistic classifier on the residualised training features and test on residualised test features.
- Sensitivity: fixed Ridge alpha 0.1 / 1 / 10.

### Per-unit selectivity
- Time selectivity eta^2 = between-time-bin sum of squares / total sum of squares over the 100 rate samples of a unit.
- Content selectivity = adjusted R^2 of a linear regression of 100 samples' rate on the 53 content indicators (content_r2_adj).
- OOF per-unit time selectivity: residuals for every sample were obtained from the fold model trained without it, then eta^2 computed on these OOF residuals.
- Cell-type comparisons: Mann-Whitney U; within-session label permutations (2,000); OLS adjustment for log total spikes, brain region dummies.

## 3. Results

![Figure 1: time decoding before and after in-sample vs out-of-fold content residualization](fig1_oof_residualization.png)

*Figure 1. Mean 20-bin time decoding accuracy across 29 SUMMER sessions for raw, controls, in-sample residualization, fixed-alpha OOF and RidgeCV OOF.*


### Time decoding (raw)
- 29 sessions, mean accuracy .595 (median .590, range .390–.770; chance .05). 29/29 sessions had permutation p=.01 (minimum with 100 permutations).
- Control: a single feature (the population mean rate) gives .102; subtracting the per-sample population mean keeps accuracy at .597 -> the time signal is not a global drift.

### In-sample content residualization is misleading
- In-sample: .595 -> .066 (looks like full explanation).
- Fixed-alpha OOF: .226 (alpha 0.1), .330 (alpha 1), .493 (alpha 10).
- RidgeCV OOF (auto alpha; usually 1–10): mean .395.
- Thus content explains roughly (0.595-0.395)/(0.595-0.05) ~ 37% of the normalized accuracy gain; a large residual time signal remains.

### Per-unit time selectivity and content
- 1,178 labelled single units (1,087 pyramidal, 91 interneuron): raw time eta^2 mean .455, median .418.
- In-sample content residual eta^2 mean .194 (this is the optimistic one).
- OOF content residual eta^2 mean .294; correlation with raw .81.
- Session-level OOF decoding accuracy correlates .40 with mean unit-level OOF eta^2.
- content selectivity (adj R^2): interneuron .217 vs pyramidal .211 (p=.746; permutation .416) — no cell-type difference. r(time eta^2, content R^2) = .59.

![Figure 2: per-unit time selectivity and cell type](fig2_perunit_eta2.png)

*Figure 2. Left: per-unit raw time eta2 vs OOF content-residual eta2 (n=1,178 labelled single units). Right: mean OOF residual eta2 by cell type.*

### Cell type (pyramidal vs interneuron)
- Raw time eta^2: interneuron .506 vs pyramidal .451 (MWU p=.0072; within-session permutation p=.0045).
- But n_spikes (median 9,099 vs 4,827) is a confound. adjust log n_spikes: coef .036, t=1.95, p=.051; + brain region: .042, t=2.26, p=.024.
- Highest n_spikes quartile reverses (.508 vs .545).
- OOF content-residual time eta^2: .324 vs .291 (permutation p=.0135); adjusted for log n_spikes t=1.47 (ns), +region t=1.82 (p~.07).
- Conclusion: no robust cell-type difference.

## 4. Limitations
- Only one dataset (SUMMER); no independent replication.
- 29 sessions, only 91 interneurons (0–8 per session); limited power for cell-type effects.
- Content indicators are coarse and derived from film annotations; they are not a full model of sensory information. Residualisation is linear/Ridge only.
- OOF selection of alpha still uses part of the data; nested CV would be preferable.
- Time axis is based on the first/last spike; boundaries are approximate.
- No behavioural memory task in SUMMER; no direct link to memory success.
- This is a technical brief, not a peer-reviewed submission.

## 5. Reproducibility
- Derived tables: `data/ses1616_*.csv` (time decode, time perm, content selectivity, content residualization, OOF residualization), `data/cache1616_time/`, `data/cache1616_content_Y/`.
- Code and report: https://github.com/A111222333444555/summer-time-content-oof ; Zenodo (concept DOI, all versions): https://doi.org/10.5281/zenodo.25489373
- Data: DANDI 001616 (v0.260702.0824).

## References

1. Xiao X., Rutishauser U., Valiante T.A., Taxidis J. (2026). Time Cells in the Human Brain Support Working Memory Maintenance. bioRxiv. doi:10.64898/2026.01.12.699074. https://pubmed.ncbi.nlm.nih.gov/41648128/
2. Keles U. et al. (2024). Multimodal single-neuron, intracranial EEG, and fMRI brain responses during movie watching in human patients. Scientific Data 11:214. https://doi.org/10.1038/s41597-024-03029-1
3. SUMMER data descriptor (2026). Human neuron activity during an 83-minute movie from 2,286 neurons and 29 patients. Scientific Data. https://doi.org/10.1038/s41597-026-07955-0 (PMID 42533002)
4. Neural manifolds dynamically encode and transform visual category and attentional information to support human goal-directed visual search (2026). PMID 43165517.
5. Learning of visual sequences by neurons in the human hippocampus (2026). PMID 43118924.
6. Cross-region neuron co-firing mediated by ripple oscillations supports distributed working memory representations (2026). PMID 42587070.
7. Brain-wide single-neuron bases of working memory for sounds in humans (2025). PMID 41292966.
