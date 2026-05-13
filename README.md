# 20.440 Sp26 William Sun, Coco Zhang
# Host Transcriptional Programs, Not Microbial Composition, Correlate With Inflammatory Bowel Disease

## Overview
Inflammatory bowel disease (IBD), including Crohn’s disease (CD) and ulcerative colitis (UC), has been linked to gut microbiome alterations, yet prior studies report inconsistent differences in microbial composition between IBD and healthy individuals. This raises the question of whether disease is primarily driven by microbial community structure or host biology. Here, we integrate host transcriptomic and microbial metagenomic data from intestinal biopsies to compare their relative contributions to disease.  
This repository contains the notebook, source data, and generated figures for our course project analyzing host–microbiome contributions to inflammatory bowel disease (IBD).  

## Repository contents
.  
├── README.md  
├── main.ipynb  
├── data/  
│   ├── hmp2_metadata_2018-08-20.csv  
│   ├── host_tx_counts.tsv  
│   ├── taxonomic_profiles.tsv  
│   └── pathabundances_3.tsv  
└── figures/  
    ├── 1a.png  
    ├── 1b.png  
    ├── 2.png  
    ├── 3a.png  
    ├── 3b.png  
    └── 4.png  

All analyses are contained in `main.ipynb`. The notebook performs the following steps:
1. Load and cleanup data
2. Match samples across datasets using metadata
3. Construct a host inflammatory score from canonical inflammatory genes
4. Visualize host inflammatory variation across diagnosis groups
5. Compare host vs microbial structure using PCA
6. Train and fit random forest classifiers using host, microbial, and combined feature sets
7. Test associations between selected microbial pathways and host inflammation

To reproduce the results, simply clone the repository as-is and run all cells in the main jupyter notebook in order. The notebook will generate the figures and save them to the figures/ directory if the save paths are configured accordingly.

## Requirements
The notebook uses standard Python scientific libraries, including:
- pandas
- numpy
- seaborn
- matplotlib
- scipy
- scikit-learn
- statsmodels

## Data source
All data files were obtained from the [IBD Multi’omics Database (IBDMDB)](https://ibdmdb.org/results). The repository includes the four files used in the analysis:
- hmp2_metadata_2018-08-20.csv
- host_tx_counts.tsv
- taxonomic_profiles.tsv
- pathabundances_3.tsv

These files were used exactly as input to the notebook.

## Reference
Lloyd-Price, J., Arze, C., Ananthakrishnan, A. N., et al. (2019). Multi-omics of the gut microbial ecosystem in inflammatory bowel diseases. *Nature*, 569(7758), 655–662.
