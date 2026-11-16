# RoofUnmix

Do more spectral channels, especially SWIR, help separate roof materials and estimate their proportions in a mixed pixel? This project tests that on 1,933 roof spectra from the [DLR urban spectral library](https://doi.org/10.5281/zenodo.12192460), motivated by the material confusions reported in [RoofNet](https://arxiv.org/html/2505.19358v3).

**[→ Full analysis notebook](notebooks/RoofUnmix_Story.ipynb)**

## Data

The spectra come from airborne HyMap imagery over Dresden, Potsdam and Munich. The library has 113 channels from 455 to 2449 nm. Its nine roof classes are grouped into five materials: metal, clay tile, membrane, asphalt and concrete.

<p align="center">
  <img src="figures/jilge2017_figure2.jpg" width="62%" alt="HyMap acquisition over Munich">
  <br><sub>Figure 2 of <a href="https://doi.org/10.3390/s17081826">Jilge et al. (2017)</a>, <i>Sensors</i> 17, 1826, reproduced unchanged under <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>.</sub>
</p>

<p align="center">
  <img src="figures/fig2_spectra.png" width="92%" alt="Median spectra of the five unmixing subtypes">
  <br><sub>Median spectra with 25th–75th percentile bands for the five subtypes used in unmixing. Grey columns mark the RGB and SWIR channels.</sub>
</p>

## Separability

<p align="center"><img src="figures/fig3_lda_projections.png" width="92%" alt="LDA projections for full spectrum, S2-style and RGB"></p>

<p align="center"><img src="figures/fig4_confusion.png" width="100%" alt="LDA confusion matrices for five channel sets"></p>

With fewer channels, metal and membrane roofs become hard to separate linearly. Metal/membrane JM distance is 0.63 with RGB versus 1.96 with ten S2-style channels, and LDA macro F1 is 0.51 versus 0.92. With RGB, 31% of membranes are predicted as metal and 34% of metals as membrane. Metal is never predicted as clay, so this is consistent with RoofNet's metal–membrane confusion but does not account for its metal–clay confusion.

A nonlinear 5-NN classifier is less affected (0.84 with RGB), so the size of the effect depends on the classifier. The LDA projections are fitted on all labelled spectra and show a best case rather than held-out performance.

## Unmixing

Metal and membrane spectra are mixed at known ratios and unmixed with MESMA. In the visible channels, reflectance barely changes as the mix changes. In the SWIR channels it changes 3× more, and in the opposite direction.

<p align="center"><img src="figures/fig5_mixture_progression.png" width="92%" alt="How each channel responds to the membrane fraction"></p>

| MESMA error (pp) | Full (113) | S2-style (10) | RGB + SWIR (5) | RGB (3) |
|---|:---:|:---:|:---:|:---:|
| Mean | **7.61** | **8.98** | **10.59** | **22.77** |

Adding two SWIR channels to RGB cuts the error by **12.18 pp** (95% CI 9.21–15.01). With RGB alone, MESMA shows no clear improvement over always guessing 50/50 (24 pp).

<p align="center"><img src="figures/fig6_unmixing_error.png" width="92%" alt="Unmixing error by channel view and the SWIR gain"></p>

## Caveats

- The mixing coefficient α is synthetic. No background components, added noise or 20 m imaging is simulated.
- Physical-roof IDs are unavailable, so the scores may be optimistic.
- Classification results are loaded from saved analyses. Only the unmixing experiment is fully reproducible here.

## Reproduce

```sh
python -m pip install -r requirements.txt
```

Then open [the notebook](notebooks/RoofUnmix_Story.ipynb) and run all cells. Figures are saved to `figures/`.

Details: [methods](docs/METHODS.md) · [data sources and attribution](docs/DATA_SOURCES.md).

## License

Code and text: [MIT](LICENSE). The spectra in `data/` (Heiden et al., 2024) and `figures/jilge2017_figure2.jpg` (Jilge et al., 2017) remain under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
