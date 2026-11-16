# Methods

Classification results (Part 1) are loaded from saved analyses. The unmixing experiment (Part 2) runs in full in `notebooks/RoofUnmix_Story.ipynb`.

## Data and channel views

The 1,933 roof spectra are mapped to five groups using the nine material codes in `data/material_inventory.csv`. The full spectrum has 113 wavelengths. Each simulated channel is the mean reflectance inside an inclusive wavelength interval; the intervals are listed under `sensors` in `data/separability_detail.json` and in Appendix A of the notebook.

Classification compares the full spectrum, S2-style (10), WV3-style VNIR+SWIR (10), RGB+NIR (4) and RGB (3). Classification RGB uses WorldView-style intervals: 450–510, 510–580 and 630–690 nm. The ten-channel sets are selected channels, not complete sensor configurations. Going from RGB to S2-style changes the visible intervals and adds red-edge, NIR and SWIR at once, so this comparison does not isolate SWIR.

## Separability

Jeffries–Matusita (JM) distance measures the separation between Gaussian distributions fitted to two classes, on a 0–2 scale, using all records. Each covariance gets a small diagonal regularizer (1e-6 × max(1, mean diagonal)). A value near 2 indicates well-separated fitted distributions; it does not guarantee classification accuracy, especially when a class has several spectral modes.

## Classification

Evaluation used stratified five-fold cross-validation repeated five times (seed 20260907), with the same fold assignment for every channel set. Folds split individual spectra, because physical-roof IDs are unavailable.

- **Regularized LDA:** pooled within-class covariance shrunk by 0.15 toward a scaled identity, with training-fold class priors.
- **5-nearest neighbours:** training-fold standardization and majority voting.

Reported macro F1 is the mean over the 25 folds. The confusion matrices pool out-of-fold predictions from the first repeat, so each record has one prediction. The LDA projections in Figure 3 are separately fitted Fisher projections (0.15 shrinkage) on all labelled records and are therefore descriptive.

## Unmixing data

`data/mesma_spectra.csv` holds 523 spectra: 375 training spectra (75 each for RALU, RCOP, RZIN, RPVC and RPOL), 48 development spectra and 100 test spectra. The 24 development pairs and 50 test pairs are in `data/dev_pairs.csv` and `data/test_pairs.csv`. No spectrum appears in more than one role, and each test spectrum appears in exactly one pair. The six metal/membrane combinations have 9, 9, 8, 8, 8 and 8 test pairs.

Each mixture is `(1 - alpha) * metal + alpha * membrane`, with alpha in {0.1, 0.3, 0.5, 0.7, 0.9}, using the original reflectance values.

## Unmixing methods

**MESMA** follows the multiple-endmember approach of Roberts et al. (1998), restricted to one metal and one membrane endmember without shade. For each candidate pair the fraction is `clip(dot(y - m, r - m) / dot(r - m, r - m), 0, 1)` (denominator floored at 1e-20), and the candidate with the smallest mean squared residual is selected. Ties follow the fixed candidate order.

Each subtype contributes 20 training reference spectra: the spectral-angle medoid first, then repeatedly the spectrum farthest from those already chosen. Selection uses normalized spectra; fitting uses the original amplitudes. The bundle size of 20 was chosen from {1, 3, 5, 10, 20} on the development pairs using the full spectrum, and the same references are used in every view. This gives 3 × 2 × 20 × 20 = 2,400 candidates.

**Mean CLS** applies the same fit to the six pairs of subtype mean spectra. **Constant 50/50** always predicts 0.5.

True subtypes and fractions are used only for scoring.

## Channel views for unmixing

Full (113), S2_10 (10), RGB_SWIR (5) and RGB (3); intervals are in `data/unmixing_protocol.json`. Unmixing RGB uses 458–523, 543–578 and 650–680 nm. RGB_SWIR adds 1565–1655 and 2100–2280 nm to exactly those channels. Channel averaging preserves the linear mixing coefficient.

## Evaluation

Case error is `100 * |estimated_alpha - true_alpha|` in percentage points. It is averaged over the five ratios within each pair and then over the 50 pairs.

Intervals come from 10,000 bootstrap resamples of pairs within the six subtype strata (seed 20260910), using the same resamples for every method and view. They are pointwise 2.5th–97.5th percentile intervals without multiplicity adjustment and reflect only the variation across pairs in this split. The main contrast is RGB minus RGB_SWIR error (positive values favour SWIR). All contrasts are listed in Appendix C of the notebook.

Appendix B counts Mean CLS estimates at the 0/1 boundary: 26, 31, 29 and 72 of 250 cases for Full, S2_10, RGB_SWIR and RGB. All RGB boundary estimates are 0.

## Figures

Running the notebook writes every figure to `figures/` as PNG.

1. Acquisition context (Jilge et al. 2017, Figure 2).
2. Median spectra and 25th–75th percentile bands of the five unmixing subtypes, with the RGB and SWIR channels marked.
3. LDA projections for the full spectrum, S2-style and RGB, with 95% Gaussian ellipses.
4. Row-normalized LDA confusion matrices for all five classification views.
5. Test pair 0 (aluminum + PVC): pure spectra, mixtures, and reflectance in each RGB_SWIR channel versus the PVC fraction.
6. Unmixing error by view with 95% intervals, and the per-pair RGB − RGB_SWIR difference.
7. True versus estimated membrane fraction for MESMA in all 250 cases per view.

## Other data files

`source_inventory.csv` and `source_structure.json` record counts and dimensions of the source library.
