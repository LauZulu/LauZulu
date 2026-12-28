<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img alt="Laura Zuluaga Pineda: computational biology for aging clocks, single-cell data and biostatistics" src="assets/header-light.svg" width="100%">
</picture>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/greeting-dark.svg">
    <img alt="Hola, I'm Laura. Computational biologist who writes the code." src="assets/greeting-light.svg" width="760">
  </picture>
</p>

<p align="center">
  <a href="mailto:laura.zuluaga0712@gmail.com"><img src="https://img.shields.io/badge/Email-laura.zuluaga0712-EA4335?style=flat&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://www.linkedin.com/in/laura-zuluaga-pineda"><img src="https://img.shields.io/badge/LinkedIn-laura--zuluaga--pineda-0A66C2?style=flat&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://www.instagram.com/laura.zuluagap"><img src="https://img.shields.io/badge/Instagram-laura.zuluagap-E4405F?style=flat&logo=instagram&logoColor=white" alt="Instagram" /></a>
  <img src="https://img.shields.io/badge/Open%20to-research%2C%20data%20science%20%26%20PhD%20·%20Jan%202027-0f8a74?style=flat" alt="Open to research, data science and PhD roles from January 2027" />
  <img src="https://komarev.com/ghpvc/?username=LauZulu&label=Profile%20views&color=3b5bdb&style=flat" alt="Profile views" />
</p>

<br>

I study **how we measure biological age, and when those measurements break.**

Most clinical aging clocks were fit at sea level on European-ancestry cohorts. My work asks whether they stay calibrated for people who don't look like the training data, starting with Bogotá at 2,600 m, where altitude shifts the very biomarkers the clocks rely on.

<table>
<tr>
<td valign="top" width="56%">

**My story**

I started at the bench: cell culture, PCR and antibiotic-resistant bacteria in a human genetics lab. Then oncology trials at MSD taught me how fragile clinical data can be. I learned to code because my questions outgrew Excel, and now I write the pipelines, the statistics and, at hackathons, the apps around them.

I also care about who gets to do science. I led IEEE Women in Engineering at Uniandes and co-founded a youth AI community in Bogotá.

</td>
<td valign="top" width="44%">

**Current focus**

- Aging clocks in underrepresented populations
- Uncertainty for individual biomarker estimates
- Single-cell and 3D tools for exploring biology
- AI for health in Latin America

**Open to**

- Research and data-science roles
- PhD positions starting 2027
- Collaborations and hackathon teams

</td>
</tr>
</table>

### 🧬 About me

```r
laura <- list(
  role      = "Computational biologist who writes the code",
  based_in  = "Bogotá, Colombia (UTC-5) · open to remote",
  education = c("MSc Computational Biology, Universidad de los Andes",
                "BSc Biology + BSc Microbiology, Universidad de los Andes"),
  thesis    = "Is the PhenoAge aging clock still calibrated at 2,600 m?",  # defended Dec 2026
  before    = "Clinical Data Manager, oncology trials, MSD (ICH-GCP)",
  thinks_in = c("R", "Python", "SQL", "Bash"),
  loves     = c("bootstrap intervals", "UMAPs that make sense", "proteins in 3D", "XR for science"),
  next_step = "Research, data science or PhD roles from January 2027",
  speaks    = c(es = "native", en = "C1", fr = "A2")
)
```

- 🔬 Built a clinical cohort from **398 de-identified lab reports** and audited an aging clock against **8,491** NHANES reference adults
- 🧫 Ran **scRNA-seq** of skin cells meeting a fungus (*Malassezia*), from QC to cell–cell communication, with an MIT MISTI internship
- 💊 Managed patient-level data for **global oncology trials** at MSD
- 🥽 Finalist at **MIT Reality Hack** with a mixed-reality therapy for facial paralysis; I also built a game where Big-O, De Bruijn graphs and Burrows–Wheeler are creatures
- 🌎 Co-founded **Young AI Leaders Bogotá** and helped run PresidencIA, Latin America's first youth-led presidential AI forum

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

### 🔭 Research

**Clinical aging clocks under covariate shift.** MSc thesis with the BIOMAC group (Uniandes) and HumanoLab. I built a cohort of 118 adults from 398 de-identified lab reports and tested whether PhenoAge stays calibrated against an NHANES IV Hispanic reference (8,491 adults). Altitude raises RDW and MCV, and the clock can read that physiology as faster aging.

**Uncertainty in individual estimates.** How wide is one person's biological-age estimate once laboratory error and calibration are accounted for? Bootstrap intervals, permutation tests for lab effects, and Monte Carlo propagation of measurement error.

**Single-cell host–microbe biology.** Keratinocyte responses to *Malassezia globosa* in inflammatory skin-disease models, using scRNA-seq, Seurat and CellChat. CeMoP group, Uniandes, with an MIT MISTI research internship.

### 🧠 Ten things I do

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

### 🛠️ Tech stack

**Languages I think in**

<table align="center"><tr>
    <td align="center" width="86"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/r/r-original.svg" width="40" height="40" alt="R" /><br><sub><b>R</b></sub></td>
    <td align="center" width="86"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/python/python-original.svg" width="40" height="40" alt="Python" /><br><sub><b>Python</b></sub></td>
    <td align="center" width="86"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/azuresqldatabase/azuresqldatabase-original.svg" width="40" height="40" alt="SQL" /><br><sub><b>SQL</b></sub></td>
    <td align="center" width="86"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/bash/bash-original.svg" width="40" height="40" alt="Bash" /><br><sub><b>Bash</b></sub></td>
    <td align="center" width="86"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/java/java-original.svg" width="40" height="40" alt="Java" /><br><sub><b>Java</b></sub></td>
</tr></table>

**Data and machine learning**

<table align="center"><tr>
    <td align="center" width="86"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/rstudio/rstudio-original.svg" width="40" height="40" alt="RStudio" /><br><sub><b>RStudio</b></sub></td>
    <td align="center" width="86"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/pandas/pandas-original.svg" width="40" height="40" alt="pandas" /><br><sub><b>pandas</b></sub></td>
    <td align="center" width="86"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/numpy/numpy-original.svg" width="40" height="40" alt="NumPy" /><br><sub><b>NumPy</b></sub></td>
    <td align="center" width="86"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/scikitlearn/scikitlearn-original.svg" width="40" height="40" alt="scikit-learn" /><br><sub><b>scikit-learn</b></sub></td>
    <td align="center" width="86"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/jupyter/jupyter-original.svg" width="40" height="40" alt="Jupyter" /><br><sub><b>Jupyter</b></sub></td>
</tr></table>

**Bioinformatics**

<p align="center">
<img src="https://img.shields.io/badge/Seurat-scRNA--seq-3b5bdb-Seurat?style=flat-square" alt="" /> <img src="https://img.shields.io/badge/CellChat-cell%20communication-3b5bdb-CellChat?style=flat-square" alt="" /> <img src="https://img.shields.io/badge/STARsolo-10x-3b5bdb-STARsolo?style=flat-square" alt="" /> <img src="https://img.shields.io/badge/Terra.bio-cloud%20workflows-3b5bdb-Terra.bio?style=flat-square" alt="" /> <br>
<img src="https://img.shields.io/badge/QIIME2-microbiome-0f8a74-QIIME2?style=flat-square" alt="" /> <img src="https://img.shields.io/badge/DADA2-amplicons-0f8a74-DADA2?style=flat-square" alt="" /> <img src="https://img.shields.io/badge/MAFFT%20%2B%20FastTree-phylogenies-0f8a74-MAFFT?style=flat-square" alt="" /> <img src="https://img.shields.io/badge/3Dmol.js-PDB%20structures-c2255c-3Dmol.js?style=flat-square" alt="" /> <img src="https://img.shields.io/badge/tidyverse-R-c2255c-tidyverse?style=flat-square" alt="" /> </p>

**Compute and workflow**

<table align="center"><tr>
    <td align="center" width="86"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/linux/linux-original.svg" width="40" height="40" alt="Linux" /><br><sub><b>Linux</b></sub></td>
    <td align="center" width="86"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/git/git-original.svg" width="40" height="40" alt="Git" /><br><sub><b>Git</b></sub></td>
    <td align="center" width="86"><img src="https://cdn.simpleicons.org/github/888888" width="40" height="40" alt="GitHub" /><br><sub><b>GitHub</b></sub></td>
</tr></table>
<p align="center">
<img src="https://img.shields.io/badge/Slurm-HPC-59636e-Slurm?style=flat-square" alt="" /> <img src="https://img.shields.io/badge/OpenMP%20%2B%20MPI-parallel-59636e-OpenMP?style=flat-square" alt="" /> <img src="https://img.shields.io/badge/Dask-distributed-59636e-Dask?style=flat-square" alt="" /> </p>

**Prototyping and 3D, the hackathon side**

<table align="center"><tr>
    <td align="center" width="86"><img src="https://cdn.simpleicons.org/nextdotjs/888888" width="40" height="40" alt="Next.js" /><br><sub><b>Next.js</b></sub></td>
    <td align="center" width="86"><img src="https://cdn.simpleicons.org/threedotjs/888888" width="40" height="40" alt="Three.js" /><br><sub><b>Three.js</b></sub></td>
    <td align="center" width="86"><img src="https://cdn.simpleicons.org/vercel/888888" width="40" height="40" alt="Vercel" /><br><sub><b>Vercel</b></sub></td>
    <td align="center" width="86"><img src="https://cdn.simpleicons.org/unity/888888" width="40" height="40" alt="Unity" /><br><sub><b>Unity</b></sub></td>
    <td align="center" width="86"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/blender/blender-original.svg" width="40" height="40" alt="Blender" /><br><sub><b>Blender</b></sub></td>
    <td align="center" width="86"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/flutter/flutter-original.svg" width="40" height="40" alt="Flutter" /><br><sub><b>Flutter</b></sub></td>
</tr></table>

### 🚀 Selected work

| | |
|---|---|
| **[phenoage-transport](https://github.com/LauZulu/phenoage-transport)** | Transporting PhenoAge to a high-altitude cohort. On a synthetic cohort, density-ratio reweighting (uLSIF, KLIEP) leaves a +5.5-year bias, while a mechanistic biomarker correction brings it to +0.1. `Python` `scikit-learn` |
| **[nomka](https://github.com/LauZulu/nomka)** | k-mer distances between metagenomes, reproducing Simka (Benoit et al., 2016) and extending it to merge k-mers that differ by one SNP. BCOM4006, Algorithms in Computational Biology. `Python` |
| **[Moirai](https://moirai.uo.ar)** | A biological-age digital twin: PhenoAge plus 10,000 Monte Carlo trajectories to simulate how biomarkers could evolve. Team of four, Platanus Hack 26. `Python` `NumPy` |
| **[BioSign](https://biosign.vercel.app)** | Computational biology you navigate with your hands, built for Deaf researchers and students. Hand gestures trigger AI agents over real 3D proteins. `MediaPipe` `3Dmol.js` `Next.js` |
| **SmileSync** | Mixed-reality therapy for facial paralysis on Meta Quest, with a conversational avatar and face tracking. Finalist, Founders Lab, MIT Reality Hack 2025. `Unity` `XR` |
| **scRNA-seq, host–microbe** | Keratinocyte response to *Malassezia*. *Private: data under institutional agreement.* |

### 🏆 Recognition

- 🥉 3rd place, 4th Hack-Nation Hackathon (2026)
- 🥽 Finalist, Founders Lab, MIT Reality Hack (2025)
- 🥈 2nd place, Execute The Idea, with COCO Health (2026)
- 📜 NVIDIA Deep Learning Institute, Applications of AI for Anomaly Detection · Stanford, AI in Healthcare

### 🌱 Beyond the lab

<p>
  <img src="https://img.shields.io/badge/Young%20AI%20Leaders-Bogotá%20hub-3b5bdb?style=flat-square" alt="Young AI Leaders Bogotá" />
  <img src="https://img.shields.io/badge/IEEE%20WIE-Uniandes-00629B?style=flat-square&logo=ieee&logoColor=white" alt="IEEE Women in Engineering Uniandes" />
  <img src="https://img.shields.io/badge/OASIS-XR%20group-c2255c?style=flat-square" alt="OASIS immersive technologies group" />
  <img src="https://img.shields.io/badge/Universidad%20de%20los%20Andes-MSc-f2b84b?style=flat-square" alt="Universidad de los Andes" />
</p>

Co-founder of Young AI Leaders Bogotá (ITU AI for Good network) · Former co-founder and CGO of [COCO Health](https://cocohealth.app) · President, IEEE Women in Engineering Uniandes (2025–26)

### 💬 Let's talk

I'm happy to talk about **aging clocks and altitude**, **single-cell data**, **XR for teaching biology**, **AI for health in Latin America**, or a hackathon idea you can't stop thinking about.

📫 **laura.zuluaga0712@gmail.com** · [LinkedIn](https://www.linkedin.com/in/laura-zuluaga-pineda) · [Instagram](https://www.instagram.com/laura.zuluagap)
Write to me in Spanish or English.

<sub>Clinical and institutional work lives in private repositories under data-protection agreements. Public repositories use synthetic or open data. The animations above are illustrative and use synthetic data.</sub>
