# NeutIFN-15 in human tumors

This repository accompanies *Whole-tumor scores of a neutrophil interferon signature report epithelial and myeloid interferon responses*. It contains the analysis software for comparing directly scored patient tumors with the response-group estimates published by Benguigui and colleagues, testing the response-group simulation design, identifying which cell types supplied a fixed interferon panel and quantifying their contribution to a whole-tumor score.

## Analyses

The [installable Python audit tool](tools/neutifn_audit/README.md) attributes a within-sample rank score to measured lineages and compares fixed patient scores with a group workflow refitted under permuted outcomes. It includes a synthetic demo and a replay against the study source tables.

| Directory | Contents |
|---|---|
| [Original analyses](legacy/README.md) | Patient-level molecular shares, exact decomposition of the rank score, same-donor blood and tumor cohorts, tumor models, clinical comparators and the reference of 19 signatures. |
| [Extended analyses](analysis/review_20261204/REPLAY.md) | Paired cohort AUCs, gene dependence, melanoma response by lineage, cancer model expression and five additional marker lists (24 total). |
| [Open response-group simulation](analysis/open_group_simulation/README.md) | Open implementation of the outcome-group imputation and simulation workflow over 270 fixed label designs: observed labels, permutations, cohort-size subsamples and label sets with known patient-level AUC (Fig. 2, Supplementary Fig. 8). |
| [Clinical comparison](analysis/clinical_reanalysis) | Figure S10 extraction, study and specimen reconciliation, scoring measured tumor expression, signed response AUCs and patient bootstrap intervals. |
| [External tumor cohorts](analysis/tumor_attribution) | Recovery-aware molecular attribution and the held-out lung cohort score decomposition. |
| [Spatial and protein validation](analysis/spatial_validation) | Visium HD whole-section denominators, GeoMx pan-cytokeratin masks and multiplex tissue protein measurements. |
| [Cell annotations and deconvolution](analysis/deconvolution_audit) | Audit of circulating epithelial labels, generation of blinded HiRes input and evaluation against measured expression. |
| [CIBERSORTx workflow](cibersortx/README.md) | IMvigor210 input reconstruction, refitting after permuting patient response labels, and separate patient-level HiRes scoring. Stanford execution requires the corresponding software access. |
| [Current figures](analysis/nc_format_20261204/README.md) | Figs. 1, 2 and 6 and Supplementary Fig. 11. Use the accompanying source-data archive and its panel index. |

## Reproduction

Use Python 3.13 and R for the study-specific scripts. The original software environment and individual stages are documented in [legacy/METHODS.md](legacy/METHODS.md). The [current analysis guide](ANALYSES.md) maps new results to entry points, source files and accessions. Individual-level third-party data are retrieved from the original repositories or their designated public releases. File names, specimen eligibility rules and score definitions are recorded in the source code.

The open response-group simulation reproduces the label-dependent steps of the published workflow with open tools; it is not CIBERSORTx. The reported AUC of 0.9681 is a value transcribed from the original supplementary figure. This repository includes no licensed Group or HiRes outputs. [Original study](https://doi.org/10.1016/j.ccell.2023.12.005) · [Supplementary Fig. S10](https://pmc-oa-opendata.s3.amazonaws.com/PMC10864002.1/mmc1.pdf#page=21)

The MIT license applies to the original software and documentation in this repository. Upstream study data, reference signatures, external packages and Stanford software retain their respective terms.
