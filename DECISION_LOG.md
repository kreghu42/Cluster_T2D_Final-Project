## Decision Log: Do T2D genetic clusters act in the tissues where disease genes change?

**Kaveeya Reghu, BIOM5350 Final Project** 

This file documents the main decisions during analysis and why each was made.

<span style='font-size:large'>**Datasets**</span><span style='font-size:large'> </span>

| Decision | Why |
| :----------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Islets: **GSE76894, GSE76895, GSE50397** | The data is public, processed (log2) data with a T2D or blood-sugar measure. Three studies would allow a meta-analysis. |
| Adipose: **GSE70353 (METSIM)** as the main fat study | 770 men with BMI recorded. The dataset is large, so it has strong statistical power. |
| **Excluded GSE9153** (initially planned in proposal) | The dataset is split across 7 two-color array platforms, measured as ratios against a pooled reference, ~5000 missing values, no gene symbols. It is not comparable to other studies. |
| Added **GSE25401** as a replacement, used for replication only | 56 women (obese vs non-obese), single platform. Not merged with METSIM, because 770 vs 56 samples means METSIM would dominate any combined result. |
| Genetics: **Suzuki 2024, Supp. Table 6** | The 1,289 T2D index variants with their 8 cluster labels (positions in hg19). |
| Comparison: **Suzuki 2024 Supp. Table 13** and **Mandla 2024 Supp. Tables 3 and 15** | Chromatin (Suzuki) and eQTL (Mandla) tissue assignments, to compare with our disease expression results. |

<span style='font-size:large'>**Sample Filtering** </span>

1. GSE76895: kept only ND and T2D samples (IGT and T3cD removed), to match GSE76894.
2. GSE50397: used 77 of 89 donors, because 12 had no HbA1c value.
3. HbA1c outliers: two donors had HbA1c &gt; 8%. Kept and not separately tested. HbA1c was modelled as continuous, but these two donors may have extra influence. 

<span style='font-size:large'>**Gene expression analysis**</span><span style='font-size:large'>  </span>

1. limma (lmFit, eBayes, topTable): standard method designed for microarray data. Empirical Bayes gives more reliable results with small samples, and the design matrix can adjust for batch, age and sex in one model.
2. Adjusted for batch in GSE76894 and GSE76895, because the groups were unevenly spread across batches.
3. Kept only ND and T2D in GSE76895, to match the other islet study.
4. HbA1c in GSE50397 (adjusted for age and sex), because it has no T2D label.
5. BMI in METSIM (adjusted for age), all men data, so no sex term.
6. log2(x+1) for GSE25401 only, because its values were not log2.
7. One probe per gene(highest average expression), because picking the lowest p-value would bias results.
8. Removed probes with no symbol or "///", because they cannot be placed at one gene position.
9. Recalculated BH FDR at the gene level. Gene was "changed" if FDR &lt; 0.05

<span style='font-size:large'>**Combining Studies** </span>

1. Checked agreement first (correlation of t-statistics): Islet pairs- study 1 vs 2  r=0.19; 1 vs 3r=0.50, 2 vs 3 r=0.13 (all positive). Adipose replication (METSIM vs GSE25401): r=0.67.
2. Stouffer's method for islets, because the studies measure different things (T2D vs ND, or HbA1c), so the z-scores put them on one scale.
   1. Only genes present in all three studies were used (11,996 genes)
   2. BH correction was applied to the combined p-values
3. Weights= √(sample size), because bigger studies are more reliable to use.
4. Rerun without GSE76895: the islet x Beta cell -PI trend (OR=1.42, p=0.025) weakened, so the three study result was kept.

<span style='font-size:large'>**Linking Genes to Variants** </span>

1. Gene position from GPL6244 annotation- Confirmed hg19 ( the same build as the Suzuki variants) because TCF7L2 sits as chr10:114,710,211, its hg19 position (hg38 would be ~112.9 Mb). A build mismatch would shift every distance.
2. 500 kb window: pre-planned in the proposal.
3. 100 kb window: sensitivity analysis, because the 500 kb over half of all genes counted as "near".  This was chosen after seeing the 500 kb result.
4. merge() by chromosome, then pmax() for distance: This is simple, and the distance is 0 if the variants is inside the gene.

<span style='font-size:large'>**Enrichment Test**</span>

1. One sided Fisher's exact test: The test asks whether changed genes are more common near a cluster 
2. "Changed"= FDR &lt; 0.05: the standard cutoff used in the course.
3. BH correction across all 16 tests: To limit false positives.
4. Liver/Lipid not interpreted: because of only 3 signals.

<span style='font-size:large'>**Figure**</span>

1. Heatmap of log2 odds ratio: 0=no effect, and the color scale runs symmetrically from -1 to 1.
2. *= FDR &lt; 0.05, † = p &lt; 0.05: shows trends without overstating them.
3. Clusters ordered by biology, so the pattern is easier to see.
4. 500 kb panel first- pre-planned in the proposal.
5. Black outlines= Suzuki chromatin assignments; the Mandla comparison is a separate table to keep the figure clear.

<span style='font-size:large'>**Comparison with Mandla 2024 (Supp. Table 15)**</span>

1. Used the Pancreatic_Islets_EUR-like and Adipose_Subcutaneous_EUR-like results, to match the ancestry and fat depot of the expression data.
2. Two pairs were significant: islet x Beta cell +PI and adipose x Metabolic syndrome.
3. Liver/lipid was dropped in the merge, because Mandla did not test it.
4. Adipose x Lipodystrophy: our OR =1.82 (FDR= 0.033); Mandla OR= 2.25 (nominal p=0.045, not significant after adjustment)

<span style='font-size:large'>**Extra Checks** </span>

1. Candidate genes: changed in fat AND an adipose eQTL gene (eg. IRS1, FAM13A).
2. Overlap test: eQTL genes were enriched among BMI-changed genes (Fisher's test,OR=1.65, P=0.018).
3. Skipped: cell-composition adjustment test is listed as a limitation.

<span style='font-size:large'>**Code choices** </span>

1. GEOquery: from the GEO guide to download data and sample information together.
2. tidyverse/ dplyr/ ggplot2: used throughout
3. readxl: The supplementary tables are Excel files 
4. str_split_i(): pulls the gene symbols out of gene_assignment, similar to cut -f2.
5. for loops instead of custom functions: easier to read 
6. Results saved as CSV's in ~/P00_Final_Project_Data/data/, so later steps can be rerun quickly.
7. sessionInfo() at the end of the notebook to record versions.
8. Code availability: all code is in a public GitHub repository: https://github.com/kreghu42/Cluster_T2D_Final-Project 
9. setwd("~/P00_Final_Project_Data") in the first cell, so the notebook finds data wherever it is run from.

