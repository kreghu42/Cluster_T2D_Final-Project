# Cluster_T2D_Final-Project
## Do T2D genetic clusters act in the tissues where disease genes change?

**Kaveeya Reghu, BIOM5350 Final Project** 

<span style='font-size:large'>**Question**</span>

Type 2 diabetes (T2D) risk variants fall into 8 genetic clusters (Suzuki et al.,2024), each linked to a different biological process (for example, beta-cell function or lipodystrophy). This project tests whether genes whose expression changes in disease are enriched near the variants of each cluster, in pancreatic islets and adipose (fat) tissue.

<span style='font-size:large'>**Approach** </span>

1. **Gene expression**: download GEO microarray data and  run limma to find genes that change with T2D, HbA1c(islets) or BMI (adipose)
2. **Meta analysis**: combine the 3 islet studies using the Stouffer's weighted z-score method 
3. **Gene-variants linking**: link each gene to the cluster variants within the 500 kb and 100 kb (sensitivity analysis).
4. **Enrichment:** run a one-sided Fisher's exact test for each tissue x cluster pair, with a BH FDR correction.
5. **Comparison:** compare the results with the chromatin (Suzuki 2024) and eQTL (Mandla 2024) tissue assignments.

<span style='font-size:large'>**Data**</span>

| Tissue | Dataset | Use |
| :------- | :--------------------------------- | :----------------------------------------- |
| Islet | GSE76894, GSE76895, GSE50397 | Meta-analysis |
| Adipose | GSE70353 (METSIM, 770 men) | Main-analysis |
| Adipose | GSE25401 (56 women) | Replication |
| Genetics | Suzuki 2024, Supp. Tables 6 and 13 | Cluster variants and chromatin assignments |
| eQTL | Mandla 2024, Supp. Tables 3 and 15 | eQTL comparison |

<span style='font-size:large'>**Data Sources**</span>

1. Download GEO expression data automatically inside the notebook with GEOquery::getGEO() (https://www.ncbi.nlm.nih.gov/geo/). 
2. Suzuki 2024 supplement:  41586_2024_7019_MOESM3_ESM.xlsx, from the supplementary information from the article (https://doi.org/10.1038/s41586-024-07019-6). 
3. Mandla 2024 Supplement: media-8.xlsx, from supplementary material (https://doi.org/10.1101/2024.07.15.24310282). 
4. All input data (GEO files and both Excel files) are in `~/P00_Final_Project_Data/data/`.

<span style='font-size:large'>**Main Results** </span>

1. 500 kb: no tissue x cluster pair was significantly enriched, because the window was too wide and counted 8,988 of 23,299 genes (39%) as near a "cluster"
2. 100 kb (sensitivity): Adipose x Lipodystrophy was enriched (OR=1.82, FDR=0.033), which matches the Suzuki chromatin assignment.
3. Islet trend: Islet x Beta cell -PI showed a trend (OR=1.42, P= 0.025, not significant after FDR), in the direction of Suzuki's chromatin data prediction. Dropping GSE76895 weakened this trend, so the three-study meta-analysis was kept.
4. Mandla comparison- eQTL enrichment was significant for Islet x Beta cell +PI and adipose x Metabolic syndrome. The 100kb results point the same way for both, but more weakly.
5. Fat Replication: METSIM and GSE25401 limma results agreed (r=0.67)
6. Gene Level: adipose eQTL genes were more likely to change with BMI ( OR=1.65, p=0.018). Candidate genes include IRS1 and FAM13A.

<span style='font-size:large'>**Repository Contents**</span>

| File | Description |
|---|---|
|`Cluster_T2D_Project.ipynb` | Full analysis (R) |
| `DECISION_LOG.md` | Every analysis decision and the reason for it |
|`heatmap_enrichment.png` | Main figure: tissue x cluster enrichment |
| `AI Implementation Plan.docx` | AI implementation plan |
| `Custer_T2D_Final Project chat history` | AI chat history |
| `README.md` | This file |

Output tables and input data are in `~/P00_Final_Project_Data/data/`.


<span style='font-size:large'>**How to run** </span>

1. Open 'Cluster_T2D_Project.ipynb' with an R kernel (built in CoCalc).
2. Install the packages:
```r
install.packages(c("tidyverse", "readxl"))
if (!requireNamespace("BiocManager"))
  install.packages("BiocManager")
BiocManager::install(c("GEOquery", "limma"))
```
3. All input data (GEO files and both Excel files) are in `~/P00_Final_Project_Data/data/`.
4. Open 'Cluster_T2D_Project.ipynb' and run it top to bottom (Kernel → Restart & Run All). The first code cell sets the working folder to `~/P00_Final_Project_Data`, so the notebook finds the data wherever it is run from. The display item is saved to `~/P00_Final_Project_Data/heatmap_enrichment.png`
5. Tested with R 4.5.2, limma 3.66.0, GEOquery 2.78.0, tidyverse 2.0.0, ggplot2 4.0.3 and readxl 1.5.0. Full versions are in 'sessionInfo()' output at the end of notebook.


<span style='font-size:large'>**Limitations**</span><span style='font-size:large'> </span>

1. The adipose contrast is obesity/BMI, not T2D 
2. The 100 kb window was chosen after seeing the 500 kb result, so that finding is exploratory.
3. The main finding rests on a small cluster (Lipodystrophy, 45 signals), and enrichment was tested in one cohort (METSIM).
4. Bulk tissue, so the results are not adjusted for cell-type composition.
5. The islet trend did not survive FDR correction.
6. The liver/Lipid cluster has only 3 signals and is not interpreted.
7. The data are cross-sectional, so we are not able to analyze if expression changes cause T2D or result from it.

<span style='font-size:large'>**AI use** </span>

Claude was used to debug, check code and outputs. The analysis and interpretation are my own. The chat history and implementation plan are in AI_use

<span style='font-size:large'>**References** </span>

1. Suzuki K. et al. (2024). Genetic drivers of heterogeneity in type 2 diabetes pathophysiology. Nature.
2. Mandla R. et al. (2024). Multi-omics characterization of type 2 diabetes associated genetic variation. medRxiv.
3. Ritchie M.E. et al. (2015). limma powers differential expression analyses. Nucleic Acids Research.

