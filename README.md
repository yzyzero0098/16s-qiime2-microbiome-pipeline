# 16S Microbiome Analysis Pipeline (QIIME2 + PICRUSt2)

This repository contains an automated workflow for 16S rRNA amplicon sequencing analysis using **QIIME2**, **PICRUSt2**, **LEfSe**, and microbial **network analysis**.

The pipeline was designed for reproducible microbiome analysis using a **Singularity container environment** on HPC systems.

---

# Pipeline Overview

The workflow consists of the following steps:

1. Data import into QIIME2
2. DADA2 denoising and ASV inference
3. Feature filtering
4. Phylogenetic tree construction
5. Diversity analysis (alpha and beta diversity)
6. Taxonomic classification
7. Export QIIME results for downstream analysis
8. Functional prediction using PICRUSt2
9. Biomarker discovery using LEfSe
10. Microbial network analysis

Pipeline structure:


FASTQ
↓
QIIME2 Import
↓
DADA2
↓
Feature Filtering
↓
Phylogenetic Tree
↓
Diversity Analysis
↓
Taxonomy Assignment
↓
Export Data
↓
PICRUSt2
↓
LEfSe
↓
Network Analysis


---

# Repository Structure


microbiome-pipeline/
│
├── scripts
│ ├── 01_qiime_import.sh
│ ├── 02_dada2_denoise.sh
│ ├── 03_feature_filtering.sh
│ ├── 04_phylogenetic_tree.sh
│ ├── 05_diversity_analysis.sh
│ ├── 06_taxonomy_assignment.sh
│ ├── 07_export_qiime_to_stamp.sh
│ ├── 08_picrust2.sh
│ ├── 09_lefse.sh
│ └── 10_network_analysis.sh
│
├── metadata
│ └── sample-metadata.txt
│
├── results
│
└── README.md


---

# Requirements

The pipeline requires the following tools:

- QIIME2
- PICRUSt2
- biom-format
- LEfSe
- SparCC
- Python 3
- Singularity

---

# Singularity Environment

This pipeline was designed to run within a Singularity container.

Example container:


qiime2-2023.9.sif


To enter the container:


singularity shell qiime2-2023.9.sif


To run scripts directly:


singularity exec qiime2-2023.9.sif bash script_name.sh


---

# Running the Pipeline

Run the scripts sequentially.


bash 01_qiime_import.sh
bash 02_dada2_denoise.sh
bash 03_feature_filtering.sh
bash 04_phylogenetic_tree.sh
bash 05_diversity_analysis.sh
bash 06_taxonomy_assignment.sh
bash 07_export_qiime_to_stamp.sh
bash 08_picrust2.sh
bash 09_lefse.sh
bash 10_network_analysis.sh


---

# Input Files

Required input files:


importing_file.csv
sample-metadata.txt
FASTQ files
silva-138-99-nb-classifier.qza


---

# Output

The pipeline generates:


table.qza
rep-seqs.qza
taxonomy.qza
core-metrics-results/
PICRUSt2 results
LEfSe biomarkers
network correlation files


---

# Notes

This pipeline uses **ASV-based analysis (DADA2)** rather than OTU clustering.

Rarefaction depth should be determined using the `alpha-rarefaction` visualization before running diversity analysis.

---

# Author

Ji-Yeong Lee

Bioinformatics researcher focusing on microbiome and multi-omics integration.
