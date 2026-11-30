# NeutIFN-15 in human tumors

This repository accompanies *Whole-tumor NeutIFN-15 captures interferon responses across cell lineages*. It contains the analysis software for identifying which cell types supplied a fixed interferon panel, quantifying their contribution to a whole-tumor score and comparing directly scored patient tumors with the response-group estimates published by Benguigui and colleagues.

## Analyses

| Directory | Contents |
|---|---|
| [Original analyses](legacy/README.md) | Patient-level molecular shares, exact decomposition of the rank score, same-donor blood and tumor cohorts, tumor models, clinical comparators and the reference of 19 signatures. |
| [Clinical comparison](analysis/clinical_reanalysis) | Figure S10 extraction, study and specimen reconciliation, scoring measured tumor expression, signed response AUCs and patient bootstrap intervals. |
| [External tumor cohorts](analysis/tumor_attribution) | Recovery-aware molecular attribution and the held-out lung cohort score decomposition. |
| [Spatial and protein validation](analysis/spatial_validation) | Visium HD whole-section denominators, GeoMx pan-cytokeratin masks and multiplex tissue protein measurements. |
| [Cell annotations and deconvolution](analysis/deconvolution_audit) | Audit of circulating epithelial labels, generation of blinded HiRes input and evaluation against measured expression. |
| [CIBERSORTx workflow](cibersortx/README.md) | IMvigor210 input reconstruction, refitting after permuting patient response labels, and separate patient-level HiRes scoring. Stanford execution requires the corresponding software access. |
| [Figures](analysis/figures) | Multicohort comparison and updated patient-level and spatial displays. |

## Reproduction

Use Python 3.13 and R for the study-specific scripts. The original software environment and individual stages are documented in [legacy/METHODS.md](legacy/METHODS.md). The [current analysis guide](ANALYSES.md) maps new results to entry points, source files and accessions. Individual-level third-party data are retrieved from the original repositories or their designated public releases. File names, specimen eligibility rules and score definitions are recorded in the source code.

The bulk-only negative-binomial control and the licensed CIBERSORTx analysis estimate different quantities. The reported AUC of 0.9681 is a value transcribed from the original supplementary figure. This repository includes no new licensed Group or HiRes outputs. [Original study](https://doi.org/10.1016/j.ccell.2023.12.005) · [Supplementary Fig. S10](https://pmc-oa-opendata.s3.amazonaws.com/PMC10864002.1/mmc1.pdf#page=21)

The MIT license applies to the original software and documentation in this repository. Upstream study data, reference signatures, external packages and Stanford software retain their respective terms.
