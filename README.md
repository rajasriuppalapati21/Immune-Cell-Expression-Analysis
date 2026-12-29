# Immune Cell Expression Analysis

### Single-Cell RNA Sequencing | Computational Biology | Bioinformatics

## 1. Project Overview

This project focuses on the computational analysis of **700 tissue-derived immune cells** using single-cell RNA sequencing (scRNA-seq) data.
The objective is to explore gene-expression patterns, identify groups of cells with similar expression profiles and investigate their possible biological identities.

The analysis was performed using Python and Scanpy in Google Colab.

## 2. Project Objectives

- Select 700 cells from a larger single-cell dataset.
- Perform quality control and data preprocessing.
- Analyze gene-expression patterns.
- Identify highly variable genes.
- Perform dimensionality reduction using PCA.
- Group cells using Leiden clustering.
- Visualize cellular populations using UMAP.
- Identify marker genes associated with each cluster.
- Explore the possible biological identities of the clusters.

## 3. Dataset Information

**Dataset:** Immune cells from an integrated dataset of 20 donors.

**Data portal**: CZ CELLxGENE Discover

**Dataset characteristics:**
- Selected cells: 700
- Genes in original selected dataset: 36,166
- Donors: 20
- Tissue sources: Endometrium and myometrium

The dataset contains single-cell RNA sequencing data from human
endometrial and myometrial tissues. A subset of 700 cells was
selected for this project.

## 4. Tools and Technologies

| Tool | Purpose |
|---|---|
| Python | Programming and analysis |
| Google Colab | Notebook environment |
| Scanpy | Single-cell RNA-seq analysis |
| AnnData | Data storage and management |
| Pandas | Data manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| SciPy | Scientific computing |

## 5. Project Workflow

The project was divided into three stages.

### Stage 1: Immune Cell Selection

**Notebook:** `01_Immune_Cell_Selection.ipynb`

- Loaded the original single-cell dataset.
- Examined the available cell-type annotations.
- Selected 700 cells from the larger dataset.
- Maintained proportional representation across the existing annotations.
- Exported the selected cells as an AnnData file.

**Output:** `immune_cells_700.h5ad`
            `immune_cells_700_metadata`

### Stage 2: Immune Cell Analysis

**Notebook:** `02_Immune_Cell_Analysis.ipynb`

The selected cells were processed and analyzed through the following steps:

1. Quality control – Examined cell and gene quality metrics.
2. Normalization – Normalized gene-expression values.
3. Log transformation – Applied logarithmic transformation.
4. Highly variable genes – Identified genes with high expression variability.
5. PCA – Reduced the dimensionality of the expression data.
6. Neighbourhood graph – Identified relationships between cells.
7. Leiden clustering – Grouped cells based on gene-expression similarities.
8. UMAP – Visualized the resulting cellular clusters.
9. Marker-gene analysis – Identified genes associated with individual clusters.

**Output:** `immune_cell_analysis_results.zip`
The zip file consists of
- Quality-control plots
- UMAP visualizations
- Cluster marker-gene tables
- Cluster comparison tables
- Analyzed 700 immune cells file

### Stage 3: Biological Interpretation

**Notebook:** `03_Biological_Interpretation.ipynb`

This stage explored the biological significance of the identified clusters.

The analysis included:

- Examination of marker genes across clusters.
- Gene-symbol annotation.
- Marker-gene dot plot generation.
- Marker-gene heatmap generation.
- Preliminary identification of possible cell populations.
- Documentation of unresolved clusters and limitations.

The interpretation was based on known marker-gene associations.

**Output:** `biological_interpretation_results.zip`

## 6. Results

Leiden clustering identified **11 clusters (0–10)** based on gene-expression similarities.

Preliminary marker-gene analysis suggested the following possible identities:

| Cluster | Preliminary identity |
|---|---|
| 0 | NK-like / cytotoxic lymphocytes |
| 1 | Cytotoxic lymphocytes |
| 2 | Antigen-presenting myeloid cells |
| 3 | Unresolved |
| 4 | Possible epithelial-like population |
| 5 | NK-like / cytotoxic lymphocytes |
| 6 | T cells |
| 7 | Mixed / unresolved population |
| 8 | Macrophage-like cells |
| 9 | Possible stromal / epithelial-like population |
| 10 | Mast cells |

These are preliminary interpretations and should not be considered definitive cell-type classifications.

## 7. Visualizations

The project generated the following visual outputs:

- Quality-control violin plots
- Quality-control scatter plots
- UMAP visualization of Leiden clusters
- UMAP visualization of original cell-type annotations
- Biological marker-gene dot plot
- Biological marker-gene heatmap

These visualizations help examine cell quality, clustering patterns and marker-gene expression across different populations.


## 8. Limitations

- The analysis was performed on a selected subset of 700 cells rather than the complete original dataset.
- Some clusters showed mixed or unexpected gene-expression patterns.
- Some Ensembl gene identifiers could not be mapped to gene symbols in the analysis object.
- The biological identities assigned to clusters are preliminary.
- Further marker-gene validation and investigation are required to establish definitive cell identities.

## 9. Future Scope

Potential extensions of this project include:

- Improving gene-symbol annotation.
- Investigating unresolved clusters.
- Validating cell identities using additional marker genes.
- Comparing gene-expression patterns between endometrium and myometrium.
- Exploring donor-specific variation.
- Performing differential gene-expression analysis.

## 10. Conclusion

This project demonstrates a computational workflow for exploring single-cell gene-expression data.

Through preprocessing, dimensionality reduction, clustering, visualization and marker-gene analysis, the study provides an initial understanding of cellular heterogeneity within the selected dataset.

It also demonstrates how computational approaches can support the investigation of biological patterns at the single-cell level.

This project was developed as an independent computational biology learning project using an existing single-cell RNA sequencing dataset.*
