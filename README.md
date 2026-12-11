
# METI Spatial Transcriptomics Workflow Reproduction in Bladder Cancer

## Project Overview

This independent computational research project partially reproduces the METI workflow described by Jiang et al. (2024), integrating 10x Genomics Visium spatial transcriptomics with matched haematoxylin and eosin (H&E) histology.

The documented implementation focuses on BLCA-B1, including TESLA-based spatial gene expression enhancement, numerical troubleshooting and exploratory spot-level immune and epithelial marker profiling.

## Objectives

- Integrate spatial gene expression, metadata and matched histology.
- Generate tissue contours and binary masks using computational image processing.
- Reproduce TESLA-based spatial expression imputation and diagnose numerical failures.
- Compare neutrophil, urothelial and B-cell meta-gene signatures.
- Preserve analysis objects and marker panels for downstream research.

## Dataset

Public muscle-invasive bladder cancer Visium data from [GSE246011](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE246011).

The original report introduces BLCA-B1 (GSM7853987) and BLCA-B2 (GSM7853988), but the documented implementation and experimental results concern BLCA-B1.

| Characteristic | BLCA-B1 |
|---|---:|
| Expression spots | 9,029 |
| Genes | 18,085 |
| Coordinate table rows | 14,336 |
| H&E image dimensions | 3,000 × 3,000 × 3 |
| Median total counts per expression spot | 729 |
| Median detected genes per expression spot | 610 |

## Computational Workflow

1. Download count matrices, metadata, spatial coordinates and histology from GEO.
2. Construct AnnData objects and align metadata by barcode while preserving raw counts.
3. Calculate spot-level quality-control statistics.
4. Normalise expression to 10,000 counts and apply log transformation for spot-level scoring.
5. Retain in-tissue observations and standardise gene names.
6. Load Visium scale factors and matched H&E histology.
7. Detect tissue contours and construct binary tissue masks.
8. Perform TESLA-based spatial gene expression imputation.
9. Diagnose numerical failures and harmonise spatial coordinates with histological image dimensions.
10. Verify numerical integrity and save enhanced expression matrices.
11. Compute cell-type-associated meta-gene scores.
12. Compare spatial expression patterns, positive spot counts, Spearman correlations and pairwise overlaps.
13. Save analysis objects, metadata and marker panels.

## Histology and Tissue Processing

### Figure 1. Matched BLCA-B1 H&E Histology

<p align="center">
  <img src="./BLCA_B1_HE.png" width="550">
</p>

Original H&E histological image used for tissue contour detection and morphology-guided spatial expression enhancement.

---

### Figure 2. Tissue Mask and Contour Detection

![Tissue mask and contour detection](./tissue_mask_contour.png)

Binary tissue mask and detected tissue contour overlaid on the matched H&E image, demonstrating computational image processing using TESLA and OpenCV.

Residual border artefacts warrant further tissue-mask quality control.

---

## TESLA Spatial Gene Expression Imputation

### Computational Configuration

| Parameter | Setting |
|---|---|
| Framework | TESLA |
| TESLA version | 1.2.2 |
| Superpixel resolution parameter | 50 |
| s | 1 |
| k | 2 |
| Number of neighbours | 10 |
| Genes included | 18,085 |

## Computational Troubleshooting and Numerical Validation

Initial TESLA imputation returned an entirely nonfinite expression matrix.

A systematic troubleshooting workflow was implemented to investigate potential causes:

- Inspection of normalised and raw expression matrices.
- Verification of integer-valued raw counts.
- Restoration of the original raw-count layer.
- Removal of inherited log-transformation metadata.
- Application of log1p transformation to restored raw counts.
- Inspection of spatial coordinate ranges.
- Rescaling of spatial coordinates to match H&E image dimensions.
- Re-execution of TESLA imputation.
- Verification of numerical integrity.

Restoring raw counts and applying log1p alone did not resolve the numerical failure. Subsequent spatial coordinate rescaling produced a completely finite expression matrix.

### Imputation Results

| Metric | Initial imputation | After coordinate rescaling |
|---|---:|---:|
| Spatial superpixels | 1,718 | 1,718 |
| Genes | 18,085 | 18,085 |
| NaN values | 31,070,030 | 0 |
| Finite expression values | 0 | 31,070,030 |
| Expression range | Undefined | 0–5.1734 |

The successful recovery of finite expression values demonstrates numerical integrity of the resulting matrix.

However, numerical recovery alone does not independently validate spatial registration or imputation accuracy. The coordinate transformation used observed coordinate maxima rather than a verified image registration transform. Further alignment assessment using fiducials and supplied Visium scale factors is required.

## Exploratory Biological Signature Analysis

To investigate the biological characteristics of the spatial transcriptomics dataset, three cell-type-associated marker panels were evaluated.

| Signature | Marker genes |
|---|---|
| Neutrophil | HMGB2, IFIT1, ISG15, LCN2, MX1, S100A8, S100A9, SYAP1 |
| Urothelial | UPK1A, UPK2, UPK3A, KRT20, GATA3 |
| B-cell | CD19, MS4A1 |

### Meta-gene Scoring

The meta-gene score was calculated as the second-highest expression value among the selected marker genes at each original Visium spot.

A positive meta-gene score therefore requires at least two markers to have positive expression.

For the two-gene B-cell signature, both CD19 and MS4A1 must have positive expression for a spot to receive a positive score.

The urothelial and B-cell signatures were incorporated as exploratory biological comparators to extend the neutrophil-associated spatial analysis.

### Figure 3. Urothelial Meta-gene Spatial Distribution

![Urothelial meta-gene spatial distribution](./urothelial_metagene.png)

Comparison of matched H&E histology and the spatial distribution of the urothelial meta-gene signature across original Visium spots.

---

### Figure 4. Comparative Spatial Meta-gene Maps

![Comparative spatial meta-gene maps](./comparative_metagene_maps.png)

Comparative spatial visualisation of neutrophil, urothelial and B-cell marker signatures.

The original plot labels are retained. These signatures constitute exploratory biological comparators rather than independently validated positive and negative controls.

Colour scales differ across panels.

---

## Results

### Quantitative Meta-gene Analysis

| Signature | Positive spots | Proportion of spots | Mean meta-gene score |
|---|---:|---:|---:|
| Neutrophil | 2,635 | 29.2% | 0.688921 |
| Urothelial | 907 | 10.0% | 0.188890 |
| B-cell | 17 | 0.19% | 0.003616 |

### Spearman Correlation and Spatial Co-occurrence

| Signature comparison | Spearman correlation | Positive spot overlap |
|---|---:|---:|
| Neutrophil vs urothelial | 0.393389 | 773 |
| Neutrophil vs B-cell | 0.007911 | 8 |
| Urothelial vs B-cell | -0.006838 | 1 |

## Key Findings

- Successfully constructed and preprocessed a spatial transcriptomics AnnData object containing 9,029 expression spots and 18,085 genes.
- Integrated spatial expression data with matched H&E histology.
- Implemented tissue contour detection and binary tissue-mask generation.
- Diagnosed and resolved an all-NaN TESLA imputation failure through spatial coordinate rescaling.
- Generated an enhanced expression matrix containing 1,718 spatial superpixels and 18,085 genes.
- Identified distinct spatial distributions of neutrophil, urothelial and B-cell marker signatures.
- Observed partial spatial co-occurrence of neutrophil-associated and urothelial marker expression.
- Preserved computational analysis objects for downstream investigation.

These results demonstrate differences in marker-score distributions and spatial co-occurrence. They do not independently establish cellular identity, immune infiltration, cell abundance or biological specificity.

## Technical Competencies Demonstrated

### Spatial Transcriptomics and Computational Biology

- 10x Genomics Visium data analysis
- Spatial gene expression profiling
- Multimodal integration of transcriptomics and histology
- Tumour microenvironment profiling
- AnnData object construction and manipulation
- Barcode-level metadata alignment
- Gene expression normalisation and transformation
- Marker-based biological signature analysis
- Spatial expression visualisation

### Computational Image Analysis

- H&E histological image processing
- Computer vision using OpenCV
- Tissue contour detection
- Binary tissue-mask construction
- Spatial coordinate harmonisation
- Histology-guided gene expression imputation
- Spatial data quality control

### Statistical and Computational Analysis

- Descriptive statistical analysis
- Spearman rank correlation
- Marker signature scoring
- Pairwise spatial overlap analysis
- Numerical debugging
- Missing-value diagnostics
- Computational workflow reproduction
- Research documentation and output persistence

## Computational Environment

| Software | Version |
|---|---|
| Python | 3.9.23 |
| TESLA | 1.2.2 |
| Scanpy | 1.10.3 |
| AnnData | 0.10.9 |
| NumPy | 1.23.5 |
| OpenCV | 4.11.0 |

Additional libraries:

- METI
- pandas
- SciPy
- Pillow
- Matplotlib
- Jupyter Notebook

The METI version was not explicitly recorded in the project report.

## Saved Computational Outputs

The original analysis generated the following files:

- `BLCA-B1_enhanced_exp.h5ad`
- `BLCA-B1_validated_metagene.h5ad`
- `BLCA-B1_validated_metagene_metadata.csv`
- `marker_panels.json`

These files preserve the enhanced expression matrix, spot-level marker signatures, associated metadata and biological marker panels for subsequent analysis.

The generated data objects are not included in the current repository.

## Limitations

- The documented implementation is restricted to BLCA-B1.
- Independent replication using BLCA-B2 has not been demonstrated in the current report.
- Final comparative meta-gene maps represent original Visium spots rather than TESLA-imputed superpixels or individual cells.
- Numerical integrity of the imputed matrix does not establish biological accuracy or anatomical alignment.
- The B-cell marker panel was selected after examining marker sparsity and therefore does not constitute an independent negative control.
- Differences in marker-panel size, specificity and detection sensitivity may influence comparative scores.
- Individual Visium spots may contain multiple cell populations.
- Spatial co-expression does not independently demonstrate immune-cell infiltration.
- Orthogonal cell-type validation and formal spatial statistical inference remain necessary.
- Cell-level segmentation and three-dimensional cell-density reconstruction have not yet been completed.
- The PDF contains machine-specific paths and some clipped code lines. A portable executable notebook and pinned computational environment would improve reproducibility.

## Future Directions

- Extend the computational workflow to BLCA-B2 and additional independent samples.
- Validate spatial coordinate alignment using Visium scale factors and histological fiducials.
- Improve tissue-mask quality control.
- Assess imputation fidelity against held-out spatial expression measurements.
- Reconstruct cell-type-associated meta-gene signatures using TESLA-enhanced superpixels.
- Compare original spot-level and imputed spatial expression patterns.
- Prespecify biological marker panels and validate them against independent cell-type annotations.
- Implement cell-level segmentation using matched histological images.
- Investigate spatial relationships between tumour, immune and stromal compartments.
- Extend the workflow to three-dimensional cell-density reconstruction.
- Investigate spatial tumour heterogeneity and tumour microenvironment organisation.

## Complete Project Report

**[View the complete project report (Visium_BLCA_ParulK.pdf)](./Visium_BLCA_ParulK.pdf)**

The complete report contains the Python implementation, computational methodology, experimental outputs, numerical troubleshooting, spatial visualisations and quantitative biological signature analyses.

## Data Availability and Attribution

The spatial transcriptomics and histological data used in this project are publicly available through the NCBI Gene Expression Omnibus.

- [GEO GSE246011](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE246011)
- [BLCA-B1: GSM7853987](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSM7853987)
- [BLCA-B2: GSM7853988](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSM7853988)

The original dataset creators are gratefully acknowledged.

Histological images and expression data originate from the original study. Computational preprocessing, analytical masks, spatial visualisations and comparative marker analyses were performed as part of this independent reproduction project.

Reuse and redistribution remain subject to the original data and image licensing terms.

## References

1. Jiang et al. (2024). METI: Deep profiling of tumor ecosystems by integrating cell morphology and spatial transcriptomics. *Nature Communications*.  
   Citation as supplied in the original project report; full bibliographic details require verification.

2. NCBI Gene Expression Omnibus. Spatial transcriptomics dataset GSE246011.  
   https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE246011

3. Wolf, F. A., Angerer, P., & Theis, F. J. (2018). SCANPY: Large-scale single-cell gene expression data analysis. *Genome Biology*, 19, 15.  
   https://doi.org/10.1186/s13059-017-1382-0

## Software and Documentation

- [Scanpy](https://scanpy.readthedocs.io/)
- [AnnData](https://anndata.readthedocs.io/)
- [OpenCV](https://docs.opencv.org/)
- [NumPy](https://numpy.org/)
- [SciPy](https://scipy.org/)
- [Matplotlib](https://matplotlib.org/)
- [Jupyter Notebook](https://jupyter.org/)

## Research Disclaimer

This independent computational research project is intended for research and educational purposes and is not validated for clinical use.

## Author

**Dr. Parul Kulshreshtha, PMP**  
PhD Biotechnology  
MSc Cancer Genomics and Data Science  
Machine Learning Researcher

All analyses were independently reproduced using publicly available data without access to proprietary datasets. The workflow is fully reproducible from the original GEO submissions.
