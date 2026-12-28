<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img alt="Laura Zuluaga Pineda: computational biology for aging clocks, single-cell data and biostatistics" src="assets/header-light.svg" width="100%">
</picture>

<br>

I study **how we measure biological age, and when those measurements break.**

Most clinical aging clocks were fit at sea level on European-ancestry cohorts. My work asks whether they stay calibrated for people who don't look like the training data, starting with Bogotá at 2,600 m, where altitude shifts the very biomarkers the clocks rely on.

MSc in Computational Biology, **Universidad de los Andes** (thesis defended December 2026). Dual BSc in Biology and Microbiology. Before research, I managed patient-level data for global oncology trials at MSD under ICH-GCP.

<br>

<table>
<tr>
<td width="50%" valign="top">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/aging-clock-dark.svg">
  <img alt="Aging-clock estimates drifting at altitude and returning to the diagonal after correction" src="assets/aging-clock-light.svg" width="100%">
</picture>
</td>
<td width="50%" valign="top">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/single-cell-dark.svg">
  <img alt="Single cells settling into clusters in a UMAP embedding" src="assets/single-cell-light.svg" width="100%">
</picture>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/protein-dark.svg">
  <img alt="A protein chain folding into a helix-loop-helix and rotating in 3D" src="assets/protein-light.svg" width="100%">
</picture>
</td>
<td width="50%" valign="top">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/kmer-dark.svg">
  <img alt="A k-mer window sliding along a DNA read and building a count spectrum" src="assets/kmer-light.svg" width="100%">
</picture>
</td>
</tr>
</table>

### Research

**Clinical aging clocks under covariate shift.** MSc thesis with the BIOMAC group (Uniandes) and HumanoLab. I built a cohort of 118 adults from 398 de-identified lab reports and tested whether PhenoAge stays calibrated against an NHANES IV Hispanic reference (8,491 adults). Altitude raises RDW and MCV, and the clock can read that physiology as faster aging.

**Uncertainty in individual estimates.** How wide is one person's biological-age estimate once laboratory error and calibration are accounted for? Bootstrap intervals, permutation tests for lab effects, and Monte Carlo propagation of measurement error.

**Single-cell host–microbe biology.** Keratinocyte responses to *Malassezia globosa* in inflammatory skin-disease models, using scRNA-seq, Seurat and CellChat. CeMoP group, Uniandes, with an MIT MISTI research internship.

### Ten things I do

| | |
|---|---|
| **Single-cell transcriptomics** | QC, normalization, PCA, UMAP and clustering in R/Seurat; cell–cell communication with CellChat |
| **Aging clocks and biomarker models** | PhenoAge implemented in R and checked against BioAge and Biolearn |
| **Resampling inference** | Bootstrap confidence intervals, permutation tests, Monte Carlo error propagation |
| **Distribution shift and calibration** | Kolmogorov–Smirnov, Cohen's kappa, density-ratio reweighting, mechanistic correction |
| **Microbiome and amplicon analysis** | QIIME2, DADA2, SILVA, MAFFT and FastTree phylogenies |
| **Alignment-free metagenomics** | k-mer distances (Bray–Curtis, Jaccard) between whole metagenomes |
| **Sequence algorithms** | Dynamic-programming alignment, De Bruijn graphs, Burrows–Wheeler, hashing |
| **3D structural visualization** | Exploring PDB structures (TP53, LRRK2, amyloid-β) in the browser with 3Dmol.js |
| **Clinical data engineering** | From raw PDF reports to an auditable, de-identified analysis cohort under ICH-GCP |
| **Reproducible compute** | HPC with Slurm, OpenMP, MPI and Dask; 10x pipelines with STARsolo on Terra.bio |

### Selected work

| | |
|---|---|
| **[phenoage-transport](https://github.com/LauZulu/phenoage-transport)** | Transporting PhenoAge to a high-altitude cohort. On a synthetic cohort, density-ratio reweighting (uLSIF, KLIEP) leaves a +5.5-year bias, while a mechanistic biomarker correction brings it to +0.1. `Python` `scikit-learn` |
| **[nomka](https://github.com/LauZulu/nomka)** | k-mer distances between metagenomes, reproducing Simka (Benoit et al., 2016) and extending it to merge k-mers that differ by one SNP. BCOM4006, Algorithms in Computational Biology. `Python` |
| **[Moirai](https://moirai.uo.ar)** | A biological-age digital twin: PhenoAge plus 10,000 Monte Carlo trajectories to simulate how biomarkers could evolve. Team of four, Platanus Hack 26. `Python` `NumPy` |
| **[BioSign](https://biosign.vercel.app)** | Computational biology you navigate with your hands, built for Deaf researchers and students. Hand gestures trigger AI agents over real 3D proteins. `MediaPipe` `3Dmol.js` `Next.js` |
| **scRNA-seq, host–microbe** | Keratinocyte response to *Malassezia*. *Private: data under institutional agreement.* |

### Recognition

3rd place, 4th Hack-Nation Hackathon (2026) · Finalist, Founders Lab, MIT Reality Hack (2025) · 2nd place, Execute The Idea, with COCO Health (2026) · NVIDIA DLI, Applications of AI for Anomaly Detection · Stanford, AI in Healthcare

### Beyond the lab

Co-founder of Young AI Leaders Bogotá (ITU AI for Good network), where we ran PresidencIA, the first youth-led presidential AI forum in Latin America · Former co-founder and CGO of [COCO Health](https://cocohealth.app) · President, IEEE Women in Engineering Uniandes (2025–26)

Spanish (native) · English (C1) · French (A2)

[LinkedIn](https://www.linkedin.com/in/laura-zuluaga-pineda) · laura.zuluaga0712@gmail.com

<sub>Clinical and institutional work lives in private repositories under data-protection agreements. Public repositories use synthetic or open data. The animations above are illustrative and use synthetic data.</sub>
