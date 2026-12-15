# AuNP_Corona_Ascitic_Fluid
# Ascitic Fluid Protein Corona and Gold Nanoparticle–Cell Interactions: Computational Analysis

## Overview

This repository contains Jupyter notebooks developed to investigate the composition of protein coronas formed on gold nanoparticles (AuNPs) following exposure to ascitic fluid and their influence on nanoparticle–cell interactions and cellular phenotypes.

The analytical workflows integrate high-content microscopy, single-cell morphological profiling, machine learning, quantitative fluorescence microscopy, SDS-PAGE densitometry, and mass spectrometry-based proteomics.

The repository is organized into twelve complementary analytical modules, covering experimental data processing, morphological characterization, concentration-dependent cellular responses, protein corona composition, and statistical analysis.

## Computational Environment and Installation

The notebooks are designed for Python execution within a dedicated Conda environment named `aunp_analysis`.

The environment configuration, including package dependencies and versions, can be provided through the `environment.yml` file.

### Installation

To recreate the environment, clone this repository and execute:

```bash
conda env create -f environment.yml
conda activate aunp_analysis
```

### Running the Notebooks

Open JupyterLab:

```bash
jupyter lab
```

Select the `aunp_analysis` Python environment as the notebook kernel.

**Note:** Some dependencies may require platform-specific adjustments. Input and output paths must be configured according to the local organization of the experimental datasets.

## Experimental Design

### Cellular Morphological Profiling

The cellular profiling experiments investigate the effects of gold nanoparticles with and without a preformed ascitic fluid protein corona on Walker-256 rat tumor cells.

The experimental design includes nine treatment groups:

| Treatment | Concentration |
|---|---|
| Non-treated | Negative control |
| AuNP | 1 µM |
| AuNP | 50 µM |
| AuNP | 75 µM |
| AuNP | 100 µM |
| AuNP + Ascitic Fluid | 1 µM |
| AuNP + Ascitic Fluid | 50 µM |
| AuNP + Ascitic Fluid | 75 µM |
| AuNP + Ascitic Fluid | 100 µM |

The morphological profiling experiments comprise three independent experimental plates, with four technical replicate wells per treatment within each plate.

### Protein Corona Characterization

Protein corona characterization includes complementary analytical approaches:

- SDS-PAGE densitometric analysis.
- Molecular weight distribution of corona-associated proteins.
- Comparative proteomic characterization of healthy rat serum and ascitic fluid protein coronas.
- Detailed characterization of the ascitic fluid protein corona.
- Exploratory functional annotation of corona-associated proteins.

The comparative proteomic dataset includes three healthy rat serum sources (RS1, RS2, and RS3) and one pooled ascitic fluid sample (RA1), with technical acquisitions performed on two acquisition dates.

Technical acquisitions are not considered independent biological replicates.

### Immunofluorescence

Quantitative immunofluorescence workflows support the investigation of marker-associated cellular responses following exposure to gold nanoparticles with and without an ascitic fluid protein corona.

The experimental design and antibody panels are defined separately for each immunofluorescence experiment.

## Computational Environment and Installation

The notebooks are designed for execution in Python within a dedicated Conda environment named `aunp_analysis`.

The computational environment can be reproduced using the corresponding `environment.yml` configuration file, when available.

### Installation

Clone or download this repository and navigate to the repository directory.

Create and activate the Conda environment:

```bash
conda env create -f environment.yml
conda activate aunp_analysis
```

### Running the Notebooks

Launch JupyterLab:

```bash
jupyter lab
```

Select the `aunp_analysis` Python environment as the notebook kernel.

Before executing the notebooks, configure the input and output paths according to the local organization of the experimental datasets.

**Note:** Some dependencies may require platform-specific adjustments.

## Repository Structure

### 01 — Single-Cell SQLite Retrieval

**Notebook:** [01_single_cell_sqlite_retrieval_ascitic_fluid.ipynb](01_single_cell_sqlite_retrieval_ascitic_fluid.ipynb)

Retrieves and organizes single-cell measurements from SQLite databases generated during CellProfiler image analysis.

**Main objectives:**

- Import cell-level measurements from SQLite databases.
- Retrieve measurements associated with nuclei, cytoplasm, and whole cells.
- Organize morphological, fluorescence intensity, texture, granularity, and spatial distribution features.
- Preserve experimental metadata and cellular identifiers.
- Combine single-cell measurements from independent experimental plates.
- Generate structured datasets for downstream analyses.

The resulting single-cell dataset provides the input for morphological profiling, acridine orange fluorescence analysis, radial distribution analysis, and granularity characterization.

### 02 — Well Aggregation, Annotation, Normalization, and Feature Selection

**Notebook:** [02_well_aggregation_annotation_normalization_ascitic_fluid.ipynb](02_well_aggregation_annotation_normalization_ascitic_fluid.ipynb)

Processes single-cell measurements to generate annotated and normalized morphological profiles suitable for statistical analysis and multivariate characterization.

**Main objectives:**

- Aggregate single-cell measurements at the well level.
- Associate measurements with experimental plate maps.
- Annotate treatments and nanoparticle concentrations.
- Normalize morphological features using median absolute deviation (MAD) robustization.
- Support normalization relative to negative controls or all samples.
- Perform morphological feature selection.
- Remove redundant features and unsuitable measurements.
- Preserve cell count information.
- Export complete and feature-selected normalized datasets.

**Key outputs:**

- `AuNP_ascitic_fluid_normalized_negcon_ALL_FEATURES_before_feature_selection.csv`
- `AuNP_ascitic_fluid_normalized_negcon_feature_select.csv`

These datasets provide the foundation for subsequent morphological profiling and statistical analyses.

### 03 — LDA, K-Means Classification, and Morphological Profiling

**Notebook:** [03_lda_kmeans_classification_ascitic_fluid.ipynb](03_lda_kmeans_classification_ascitic_fluid.ipynb)

Applies multivariate statistical methods and machine learning to investigate morphological differences associated with nanoparticle treatment and concentration.

**Main objectives:**

- Explore high-dimensional cellular morphological profiles.
- Apply Linear Discriminant Analysis (LDA) to evaluate treatment-associated separation.
- Perform Principal Component Analysis (PCA).
- Apply t-distributed Stochastic Neighbor Embedding (t-SNE).
- Perform K-means clustering.
- Evaluate clustering using elbow and silhouette analyses.
- Identify morphological features contributing to treatment discrimination.
- Investigate morphological similarity between experimental groups.
- Generate treatment-level and well-level heatmaps.
- Support the characterization of concentration-dependent phenotypic alterations.

Supervised dimensionality reduction and feature ranking are used for exploratory characterization of treatment-associated morphological differences.

### 04 — Morphological Feature Statistics

**Notebook:** [04_morphological_feature_statistics_ascitic_fluid.ipynb](04_morphological_feature_statistics_ascitic_fluid.ipynb)

Performs statistical comparisons of individual morphological features and broader categories of image-derived measurements.

**Main objectives:**

- Analyze quantitative morphological measurements.
- Compare individual features across experimental treatments.
- Perform exploratory ANOVA and Tukey's multiple-comparison tests.
- Investigate morphological alterations associated with different nanoparticle concentrations.
- Compare feature categories using Welch's t-test-based scores.
- Evaluate compartment-specific morphological responses.
- Investigate fluorescence channel-associated alterations.
- Generate statistical summaries and publication-oriented visualizations.

**Morphological feature categories include:**

- Texture
- Granularity
- AreaShape
- Intensity

**Cellular compartments include:**

- Cells
- Nuclei
- Cytoplasm
- Vesicles
- Nucleoli

**Fluorescence channels include:**

- GFP-associated fluorescence
- PI-associated fluorescence

The category-level scores derived from negative logarithms of p-values represent statistical evidence rather than the magnitude of morphological alterations.

Well-level statistical comparisons are considered exploratory because technical replicate wells within the same plate are not independent biological replicates.

### 05 — Top 50 Morphological Changes Relative to Control

**Notebook:** [05_heatmap_top50_effect_vs_control_ascitic_fluid.ipynb](05_heatmap_top50_effect_vs_control_ascitic_fluid.ipynb)

Investigates the morphological features exhibiting the strongest alterations relative to the non-treated control.

The workflow incorporates plate-level aggregation to account for the hierarchical experimental design.

**Main objectives:**

- Aggregate technical replicate wells within each experimental plate.
- Calculate morphological differences relative to the corresponding plate control.
- Identify the 50 most altered morphological features.
- Perform paired statistical comparisons at the plate level.
- Apply Benjamini–Hochberg false discovery rate (FDR) correction.
- Investigate concentration-dependent morphological alterations.
- Generate hierarchically clustered heatmaps.
- Export standardized morphological differences and statistical results.

**Important consideration:** Standardized differences displayed in the heatmaps should not automatically be interpreted as conventional effect-size statistics such as Cohen's d or Cohen's dz.

Heatmap color intensity represents the magnitude and direction of the displayed morphological differences rather than statistical significance.

### 06 — Integrated Morphological Analyses

**Notebook:** [06_integrated_morphological_analyses_ascitic_fluid.ipynb](06_integrated_morphological_analyses_ascitic_fluid.ipynb)

Integrates complementary multivariate, concentration-dependent, and machine learning approaches to characterize nanoparticle-associated cellular phenotypes.

The workflow distinguishes individual technical replicate wells, biological replicate means, and overall treatment means.

**Analytical modules include:**

#### Principal Component Analysis

- Investigate global morphological variation.
- Visualize relationships between experimental treatments.
- Evaluate concentration-associated phenotypic patterns.

#### Morphological Distance to Control

- Quantify morphological deviation from the non-treated control.
- Compare the magnitude of cellular perturbations.
- Investigate differences between nanoparticles with and without an ascitic fluid protein corona.

#### Morphological Dose–Response

- Investigate concentration-dependent morphological alterations.
- Compare nanoparticle treatments across 1, 50, 75, and 100 µM.
- Characterize differences in morphological response profiles.

#### Random Forest Classification

- Investigate treatment-associated morphological discrimination.
- Apply leave-one-plate-out cross-validation.
- Identify morphological features contributing to classification.

#### Individual Morphological Feature Analysis

- Visualize selected morphological features.
- Compare technical and biological replicate distributions.
- Investigate treatment-associated changes in individual measurements.

#### Hierarchical Clustering

- Investigate coordinated morphological alterations.
- Identify similarities between experimental treatments.
- Generate clustered heatmaps of selected morphological features.

**Important consideration:** Classification performance is exploratory. Feature selection performed before cross-validation may introduce information leakage and influence estimated classification accuracy.

### 07 — Acridine Orange Red-to-Green Fluorescence Ratio

**Notebook:** [07_acridine_orange_rg_ratio_ascitic_fluid.ipynb](07_acridine_orange_rg_ratio_ascitic_fluid.ipynb)

Quantifies the red-to-green fluorescence ratio of acridine orange using single-cell fluorescence intensity measurements.

The workflow investigates changes in acridine orange fluorescence associated with nanoparticle treatment and protein corona formation.

**Main objectives:**

- Retrieve original single-cell fluorescence intensity measurements.
- Calculate red-to-green fluorescence ratios.
- Perform quality control of fluorescence measurements.
- Investigate compartment-specific fluorescence responses.
- Aggregate single-cell measurements at the well level.
- Normalize measurements relative to the corresponding plate control.
- Aggregate technical replicates at the biological replicate level.
- Generate concentration-dependent fluorescence ratio plots.
- Investigate single-cell distributions using empirical cumulative distribution functions (ECDFs).
- Perform optional paired statistical comparisons with Holm correction.

**Fluorescence ratio:**

```text
Red-to-green ratio = AOPI integrated intensity /
                     AOGFP integrated intensity
```

**Cellular compartments include:**

- Whole cells
- Nuclei
- Cytoplasm

**Important consideration:** Acridine orange fluorescence depends on dye accumulation, local physicochemical conditions, and interactions with cellular components.

Changes in the red-to-green fluorescence ratio alone do not establish alterations in autophagic flux or identify a specific intracellular mechanism.

### 08 — Radial Distribution and Granularity Analysis

**Notebook:** [08_radial_distribution_granularity_ascitic_fluid.ipynb](08_radial_distribution_granularity_ascitic_fluid.ipynb)

Investigates the spatial organization and granularity of acridine orange-associated fluorescence across different cellular compartments.

The workflow combines single-cell radial distribution measurements and multiscale granularity features to characterize treatment-associated alterations in intracellular fluorescence patterns.

**Radial distribution features include:**

| Feature | Description |
|---|---|
| FracAtD | Fraction of total fluorescence within a radial region |
| MeanFrac | Fluorescence fraction normalized by the relative area of the radial region |
| RadialCV | Variation in fluorescence distribution within a radial region |

The radial distribution analysis considers four radial regions defined by CellProfiler.

**Granularity analysis includes:**

- Granularity features G1–G10.
- AOPI-associated fluorescence.
- AOGFP-associated fluorescence.
- Compartment-specific granularity profiles.
- Relative granularity distributions.
- Standardized differences relative to the non-treated control.

**Main objectives:**

- Retrieve radial distribution and granularity measurements.
- Process large single-cell datasets using memory-efficient approaches.
- Aggregate single-cell measurements at the well and plate levels.
- Investigate spatial fluorescence redistribution.
- Compare concentration-dependent fluorescence patterns.
- Generate radial distribution heatmaps.
- Generate schematic representations of radial fluorescence patterns.
- Generate granularity heatmaps and grouped bar charts.
- Investigate morphological differences relative to the corresponding plate control.

**Important consideration:** Radial distribution features describe the relative spatial organization of fluorescence within segmented cellular objects.

Granularity features characterize fluorescence patterns across different spatial scales and should not be interpreted directly as the physical number or diameter of intracellular granules.

### 09 — SDS-PAGE Protein Corona Densitometry

**Notebook:** [09_sds_page_protein_corona_densitometry_ascitic_fluid.ipynb](09_sds_page_protein_corona_densitometry_ascitic_fluid.ipynb)

Provides a computational workflow for densitometric characterization of protein coronas using SDS-PAGE gel images.

The workflow investigates the distribution of protein-associated staining intensity across apparent molecular weight ranges.

**Main objectives:**

- Import original TIFF images of SDS-PAGE gels.
- Define sample lanes and background regions.
- Perform lateral background correction.
- Extract densitometric intensity profiles.
- Calibrate apparent molecular weight using protein ladder information.
- Apply logarithmic molecular weight interpolation.
- Quantify integrated staining intensity across molecular weight ranges.
- Generate absolute and relative intensity heatmaps.
- Compare protein corona profiles with the ascitic fluid reference.
- Investigate relative enrichment across molecular weight ranges.

**Analytical characteristics:**

- Molecular weight range: 20–250 kDa.
- Calibration: PCHIP interpolation.
- Quantification: integrated densitometric intensity.
- Relative enrichment: log2-transformed ratios.
- Descriptive variability: mean and standard deviation.

**Important consideration:** SDS-PAGE densitometric intensity is influenced by protein staining characteristics and experimental conditions.

Apparent molecular weight and staining intensity do not establish the identity or absolute abundance of individual proteins.

Relative enrichment across molecular weight ranges should therefore be interpreted as a descriptive characterization of the protein corona.

### 10 — Comparative Protein Corona Proteomics

**Notebook:** [10_protein_corona_proteomics_ascitic_fluid.ipynb](10_protein_corona_proteomics_ascitic_fluid.ipynb)

Investigates differences in protein corona composition between gold nanoparticles exposed to healthy rat serum and ascitic fluid.

The workflow integrates normalized proteomic abundance measurements, exploratory statistical analyses, protein detection patterns, and functional annotation.

**Main objectives:**

- Import and organize normalized proteomic abundance datasets.
- Associate proteomic measurements with sample and acquisition identifiers.
- Evaluate protein detection and technical reproducibility.
- Compare healthy serum and ascitic fluid protein corona profiles.
- Investigate descriptive differences in protein abundance.
- Identify highly abundant corona-associated proteins.
- Characterize relative protein-associated LC–MS signal.
- Investigate shared and condition-associated protein detection.
- Explore functional categories associated with corona composition.
- Perform exploratory Gene Ontology enrichment analysis.

**Visualization and analytical approaches include:**

- Principal Component Analysis (PCA).
- Sample correlation analysis.
- Protein abundance heatmaps.
- Z-score heatmaps.
- Protein abundance rankings.
- Detection frequency analysis.
- Relative abundance plots.
- Tornado plots.
- Exploratory volcano plots.
- Functional signature analysis.
- Gene Ontology enrichment.

Gene Ontology analyses include:

- Biological Process (BP).
- Molecular Function (MF).
- Cellular Component (CC).

Functional annotation workflows may require access to UniProt and other external biological databases.

**Important consideration:** The ascitic fluid condition is represented by one pooled biological sample.

Technical acquisitions do not provide independent biological replication. Consequently, comparative proteomic analyses are exploratory and cannot establish population-level differences between healthy serum and ascitic fluid protein coronas.

### 11 — Ascitic Fluid Protein Corona Proteomics

**Notebook:** [11_protein_corona_proteomics_ascitic_fluid_only.ipynb](11_protein_corona_proteomics_ascitic_fluid_only.ipynb)

Provides a detailed characterization of the protein corona formed on gold nanoparticles following exposure to ascitic fluid.

Unlike Notebook 10, this workflow focuses exclusively on the ascitic fluid protein corona.

**Main objectives:**

- Retrieve normalized proteomic measurements associated with RA1.
- Evaluate protein detection across technical acquisitions.
- Identify the most abundant corona-associated proteins.
- Characterize relative and cumulative LC–MS signal contributions.
- Investigate technical reproducibility.
- Evaluate consistency between acquisition dates.
- Calculate Spearman correlations.
- Investigate coefficients of variation.
- Explore functional categories of detected proteins.
- Prepare protein identifiers for downstream biological annotation.
- Support optional protein interaction network analysis.

**Visualization and analytical approaches include:**

- Top 20 protein abundance rankings.
- Top 40 protein heatmaps.
- Relative and cumulative signal plots.
- Protein detection frequency plots.
- Spearman correlation heatmaps.
- Technical variability analysis.
- Exploratory functional category plots.

**Optional complementary analyses include:**

- STRING protein interaction networks.
- Gene Ontology annotation.
- Reactome pathway annotation.

The organism used for biological annotation is *Rattus norvegicus*.

**Important consideration:** The four technical acquisitions originate from one pooled biological ascitic fluid sample.

The analyses characterize protein corona composition and technical reproducibility rather than biological variability between independent ascitic fluid samples.

Relative LC–MS signal contributions should not be interpreted directly as absolute protein mass fractions.

### 12 — Reusable Immunofluorescence Quantification

**Notebook:** [12_immunofluorescence_quantification_ascitic_fluid.ipynb](12_immunofluorescence_quantification_ascitic_fluid.ipynb)

Provides a reusable computational workflow for quantitative analysis of immunofluorescence microscopy measurements.

The workflow supports different antibody panels, fluorescence channels, cellular compartments, and experimental conditions.

**Main objectives:**

- Import CellProfiler-generated measurements.
- Associate image-derived measurements with experimental plate maps.
- Validate treatment annotations and experimental metadata.
- Quantify marker-associated cellular responses.
- Aggregate fluorescence measurements at the well level.
- Normalize measurements relative to the negative control.
- Generate control-referenced Z-score measurements.
- Perform exploratory ANOVA and Tukey's multiple-comparison tests.
- Generate compact letter displays for statistical comparisons.
- Export processed datasets for downstream analysis.
- Generate GraphPad Prism-compatible data tables.

**Cellular compartments include:**

- Cells
- Nuclei
- Cytoplasm

The workflow can be configured for different antibody panels and experimental replicates without requiring substantial modifications to the analytical code.

**Important consideration:** Statistical comparisons performed using technical replicate wells from individual experiments are exploratory.

Independent biological replicates are required for biological-level statistical inference.

## General Analysis Workflow

The repository contains complementary analytical modules rather than a single mandatory sequential pipeline.

### High-Content Cellular Morphological Profiling

```text
CellProfiler image measurements
               |
               v
01 — Single-cell SQLite retrieval
               |
               v
02 — Well aggregation, annotation,
     normalization and feature selection
               |
               +-------------------------------+
               |                               |
               v                               v
03 — Multivariate profiling       04 — Morphological statistics
               |                               |
               +---------------+---------------+
                               |
                               v
                  05 — Top 50 morphological
                       changes versus control
                               |
                               v
                  06 — Integrated morphological
                       analyses
                               |
                               v
                  Cellular phenotypic characterization
```

### Single-Cell Fluorescence Characterization

```text
01 — Original single-cell measurements
                    |
                    +---------------------------+
                    |                           |
                    v                           v
07 — Acridine orange R/G ratio     08 — Radial distribution
                                         and granularity
                    |                           |
                    +-------------+-------------+
                                  |
                                  v
                    Intracellular fluorescence
                         characterization
```

### Protein Corona Characterization

```text
SDS-PAGE gel images
         |
         v
09 — Protein corona densitometry
         |
         v
Molecular weight-associated
protein intensity distribution


Normalized proteomic abundance data
                    |
                    +----------------------------+
                    |                            |
                    v                            v
10 — Comparative proteomics       11 — Ascitic fluid corona
                                        proteomics
                    |                            |
                    +-------------+--------------+
                                  |
                                  v
                    Protein corona composition
                    and functional characterization
```

### Immunofluorescence Analysis

```text
Immunofluorescence microscopy
              |
              v
CellProfiler measurements
              |
              v
12 — Immunofluorescence quantification
              |
              v
Marker-associated cellular responses
```

## Computational Dependencies

The notebooks are designed for execution in Python-based Jupyter environments.

Depending on the analytical workflow, commonly used libraries include:

| Library | Application |
|---|---|
| `pandas` | Data manipulation and organization |
| `numpy` | Numerical computation |
| `matplotlib` | Scientific visualization |
| `seaborn` | Statistical visualization |
| `scipy` | Scientific and statistical calculations |
| `scikit-learn` | Machine learning and multivariate analysis |
| `statsmodels` | Statistical analysis and multiple-testing correction |
| `pycytominer` | Morphological profiling and feature processing |
| `openpyxl` | Excel file export |
| `requests` | External biological database access |
| `Pillow` | Image processing |

Additional workflow-specific dependencies and local profile-processing utilities may be required.

Package requirements may vary between notebooks.

## Input Data Requirements

Depending on the analytical module, the workflows require:

- CellProfiler SQLite databases.
- Single-cell measurement tables.
- Experimental plate maps.
- Barcode and treatment annotations.
- Normalized morphological profiles.
- Original SDS-PAGE gel images.
- Molecular weight ladder information.
- Normalized proteomic abundance datasets.
- Proteomics sample and acquisition annotations.
- Immunofluorescence measurement tables.
- Antibody panel and experimental replicate information.

Input paths and experimental parameters should be configured before executing each notebook.

## Statistical and Methodological Considerations

The analytical workflows distinguish different levels of experimental replication, including:

- Independent biological experiments.
- Experimental plates.
- Technical replicate wells.
- Individual cells.
- Proteomic acquisition dates.
- Technical mass spectrometry injections.

Individual cells, technical replicate wells, and technical proteomic acquisitions should not automatically be considered independent biological replicates.

Where applicable, plate-level aggregation and paired comparisons are used to account for the hierarchical experimental design.

Exploratory statistical analyses, machine learning classifications, functional annotations, and descriptive protein abundance comparisons should be interpreted according to the limitations of the corresponding experimental design.

The computational workflows support the investigation of associations between protein corona composition and cellular phenotypes. These associations do not independently establish causal molecular mechanisms.

## Data Availability and Reproducibility

The computational workflows require experimental datasets generated using high-content microscopy, fluorescence microscopy, SDS-PAGE, and mass spectrometry.

Raw experimental datasets may not be included directly in this repository because of file size, storage requirements, or applicable data-sharing and intellectual property restrictions.

Users should configure local input and output directories before executing the notebooks.

Reproduction of the analyses requires access to the corresponding experimental datasets, metadata, image analysis pipelines, computational dependencies, and auxiliary scripts.

For further information regarding access to experimental research data, please contact the researchers responsible for the project.

## Research Applications

These computational workflows support research into:

- Gold nanoparticle–cell interactions.
- Ascitic fluid-associated protein corona formation.
- Nanoparticle biological identity.
- Tumor-associated biological fluids.
- High-content cellular phenotyping.
- Concentration-dependent cellular responses.
- Single-cell morphological profiling.
- Intracellular fluorescence organization.
- Acridine orange fluorescence characterization.
- Quantitative immunofluorescence.
- SDS-PAGE densitometric characterization.
- Mass spectrometry-based proteomics.
- Protein corona functional characterization.
- Multivariate statistical analysis.
- Machine learning in cellular phenotyping.
- Reproducible computational workflows in nanobiotechnology.
