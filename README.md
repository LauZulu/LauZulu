<picture>
  <source media="(max-width: 700px) and (prefers-color-scheme: dark)" srcset="assets/console-mobile-dark.svg">
  <source media="(max-width: 700px)" srcset="assets/console-mobile-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/console-dark.svg">
  <img alt="Laura Zuluaga. Understanding life, designing a healthier future. A signal travels across four biological scales, molecular, cellular, microbial and individual, above a terminal typing bioinformatics commands. Illustrative, synthetic data." src="assets/console-light.svg" width="100%">
</picture>

<p align="center">
  <a href="mailto:laura.zuluaga0712@gmail.com"><img src="https://img.shields.io/badge/Email-laura.zuluaga0712%40gmail.com-176A66?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://www.linkedin.com/in/laura-zuluaga-pineda"><img src="https://img.shields.io/badge/LinkedIn-laura--zuluaga--pineda-102A31?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <img src="https://img.shields.io/badge/Open%20to-research%2C%20data%20science%2C%20PhD%20·%202027-8F7748?style=flat-square" alt="Open to research, data science and PhD roles in 2027" />
</p>

I'm a computational biologist trained at the bench as a biologist and microbiologist. I study how living systems stay resilient, from proteins and cells to microbial communities and whole people, and I build the code and statistics to measure that honestly, including in populations that science usually leaves out.

> **The question that drives me:** how do living systems keep working under stress, across scales, and how do we measure that reliably in people who don't look like the training data?

### What I'm working on

- **Aging and resilience.** Aging clocks, biomarkers and what they miss. My MSc thesis tests whether PhenoAge stays calibrated at 2,600 m.
- **Systems biology and multi-omics.** Single-cell transcriptomics, RNA-seq, co-expression networks and metabolic flux models.
- **Host, microbiome and environment.** Host–microbe biology in skin (*Malassezia* and keratinocytes), microbial ecology and antimicrobial resistance.
- **Biomedical AI that travels.** Calibration, uncertainty and distribution shift, so models hold up outside the cohort they were fit on.
- **Women's health across the lifespan.** Reference ranges and aging clocks rarely model women's biology well. I want to change that.
- **Science anyone can explore.** 3D, XR and gesture interfaces that open computational biology to new people.

### Selected work

- **PhenoAge transport** · aging clocks  
  Does a clinical aging clock stay calibrated at high altitude in an admixed population? I built a 118-person cohort from 398 de-identified lab reports, checked my R implementation against BioAge and Biolearn, and quantified uncertainty with bootstrap, permutation and Monte Carlo methods.  
  *MSc thesis, defended December 2026. Code private pending review.*

- **AMR Atlas** · antimicrobial resistance  
  A tested pipeline for resistance surveillance in Colombia and Latin America: clinical microbiology in the OMOP data model (SQL and dbt), a target trial emulation with a validated estimator, genomic surveillance from NCBI Pathogen Detection, and **amrscan**, a dependency-free Rust tool for k-mer screening of resistance genes.  
  *In development. Public release planned.*

- **[Moirai](https://moirai.uo.ar)** · biological-age digital twin  
  How could a person's biomarkers evolve under different scenarios? My idea; I built the scientific engine in Python: PhenoAge verified against Levine 2018, Monte Carlo trajectories, percentile curves and tests.  
  *Hackathon prototype, team of four · [demo](https://moirai.uo.ar) · [code](https://github.com/agustinbarrientos/moirai)*

- **[nomka](https://github.com/LauZulu/nomka)** · metagenomics  
  How similar are two metagenomes without aligning a single read? I reimplemented Simka's k-mer distances and extended them to merge k-mers one SNP apart.  
  *Course project · [code](https://github.com/LauZulu/nomka)*

- **[BioSign](https://biosign.vercel.app)** · AI and 3D proteins  
  Can Deaf students explore protein structure with no keyboard and no sound? Built solo: hand gestures trigger AI agents over real PDB structures (TP53, LRRK2, amyloid-β).  
  *Prototype · [demo](https://biosign.vercel.app)*

- **Skin host–microbe scRNA-seq** · single-cell  
  How do keratinocytes respond to *Malassezia globosa*? Seurat pipelines from QC to clustering, and CellChat communication analysis. CeMoP group, with an MIT MISTI internship.  
  *Data under institutional agreement.*

### Toolkit

<p>
  <img src="https://img.shields.io/badge/R-276DC3?style=flat-square&logo=r&logoColor=white" alt="R" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white" alt="Rust" />
  <img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java" />
  <img src="https://img.shields.io/badge/SQL-336791?style=flat-square&logo=postgresql&logoColor=white" alt="SQL" />
  <img src="https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white" alt="Bash" />
  <img src="https://img.shields.io/badge/dbt-FF694B?style=flat-square&logo=dbt&logoColor=white" alt="dbt" />
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux" />
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git" />
</p>

- **Single-cell:** Seurat, Harmony, SingleR, CellChat, clusterProfiler, STARsolo, Terra.bio
- **Sequencing and alignment:** HISAT2, Bowtie2, samtools, IGV, TPM normalization
- **Sequence algorithms:** De Bruijn assembly, Burrows–Wheeler, k-mer indexing, dynamic programming (Java, Python, Rust)
- **Microbiome and resistance:** QIIME 2, DADA2, SILVA, MAFFT, FastTree, NCBI Pathogen Detection
- **Systems biology:** flux balance analysis, flux variability, dynamic FBA, COBRA
- **Statistics:** bootstrap, permutation tests, Monte Carlo, mixed models (lme4), Bayesian models (brms), calibration, target trial emulation
- **Engineering:** pytest, ruff, cargo, GitHub Actions CI, Slurm, MPI, Dask

### Open source

Reviewed the PhenoAge correction in [Biolearn](https://github.com/bio-learn/biolearn/pull/225), an open library of aging clocks, with an independent check from my own R implementation.

### Leadership and STEM

- **President, IEEE Women in Engineering Uniandes (2025–26).** Led the chapter, including an immersive VR event where women in technology shared their paths.
- **Paying the hackathon forward.** After reaching the Founders Lab finals at MIT Reality Hack 2025, I encouraged Uniandes' XR group, OASIS, to apply; four Uniandes students were selected from more than 1,100 applicants in 2026.
- **Co-founder, Young AI Leaders Bogotá** (ITU AI for Good network). Co-organized PresidencIA, Latin America's first youth-led presidential AI forum (~500 attendees), and co-led Build4Venezuela, a 72-hour humanitarian hackathon with 1,000+ builders in 10+ countries.
- **Recognition:** 3rd place, Hack-Nation 2026 · Finalist, Founders Lab, MIT Reality Hack 2025.

### How I work

I start from how the data were generated, because most errors are born there. I check every implementation against an independent reference, report uncertainty next to every estimate, and keep clinical data de-identified and out of public repositories. Before code, I was at the bench (human genetics, cell culture, microbiology) and in global oncology trials as a Clinical Data Manager at MSD.

### Let's collaborate

I'd like to hear from people working on aging and resilience, women's health, single-cell or microbiome analysis, antimicrobial resistance, or biomedical AI that has to hold up in new populations. Write to me in English or Spanish at **laura.zuluaga0712@gmail.com**.

Clinical and institutional work lives in private repositories under data-protection agreements. Public repositories use synthetic or open data. The console above is illustrative.
