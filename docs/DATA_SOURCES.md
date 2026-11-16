# Data sources and attribution

## DLR spectral library

Heiden, U.; Heldens, W.; Jilge, M.; Ji, C. (2024). *German image spectral library of urban surface materials*, v1.0.0. [doi:10.5281/zenodo.12192460](https://doi.org/10.5281/zenodo.12192460). Source files: `DLR.hdr`, `DLR.sli`, `lut.csv`. License: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

The library contains 5,102 labelled urban spectra extracted from HyMap imagery over Dresden, Potsdam and Munich. This project uses 1,933 roof spectra in nine classes, with 113 wavelengths from 455 to 2449 nm, after removing exact duplicates within each class.

Files derived from it:

- `data/roof_library.csv`: all 1,933 roof spectra (IDs prefixed `L`).
- `data/mesma_spectra.csv`: the 523 spectra used for unmixing (IDs prefixed `R`), with material code, role (train, dev or test) and 113 reflectance columns `Wave_<nm>` in percent. Values are exported with 17 significant digits.
- `data/dev_pairs.csv`, `data/test_pairs.csv`: development and test pair assignments.

Changes from the source: selection of roof classes and of the unmixing records, deduplication, replacement of source IDs with local IDs, and export to CSV. Both tables come from the same library. Local IDs do not identify roofs, and image coordinates are not included. This use does not imply endorsement by the authors.

## Acquisition figure

Jilge, M. et al. (2017). *Detecting Unknown Artificial Urban Surface Materials Based on Spectral Dissimilarity Analysis*. Sensors 17, 1826. [doi:10.3390/s17081826](https://doi.org/10.3390/s17081826). Figure 2 is reproduced unchanged as `figures/jilge2017_figure2.jpg` under the article's CC BY 4.0 license. It shows Munich HyMap imagery (R = 1652, G = 719, B = 543 nm; about 4 m pixels).

## MESMA

Roberts, D. A., Gardner, M., Church, R., Ustin, S., Scheer, G., and Green, R. O. (1998). *Mapping Chaparral in the Santa Monica Mountains Using Multiple Endmember Spectral Mixture Models*. Remote Sensing of Environment 65(3), 267–279. [doi:10.1016/S0034-4257(98)00037-6](https://doi.org/10.1016/S0034-4257(98)00037-6).

The notebook contains its own implementation of a fixed two-endmember variant.

## RoofNet

Tarver, Law, Getz and Miura. *RoofNet: A Global Dataset for Roof Material Identification from Earth Observation*. [arXiv v3, Section 4.2](https://arxiv.org/html/2505.19358v3); [repository](https://github.com/Climate-Energy-and-Risk-Analytics-Lab/RoofNet).

RoofNet motivates the questions; none of its imagery, labels, model weights, code or figures are included. The five material groups used here do not reproduce RoofNet's 14-class taxonomy.

## License

Code and text in this repository are released under the [MIT License](../LICENSE). The redistributed DLR spectra and the reproduced Jilge et al. (2017) figure keep their CC BY 4.0 license.
