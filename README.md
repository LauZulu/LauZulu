<picture>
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

<table>
<tr>
<td valign="top" width="50%">

**Aging and resilience**<br>
<sub>Aging clocks, biomarkers and what they miss. My MSc thesis tests whether PhenoAge stays calibrated at 2,600 m.</sub>

**Systems biology and multi-omics**<br>
<sub>Single-cell transcriptomics, RNA-seq, co-expression networks and metabolic flux models.</sub>

**Women's health across the lifespan**<br>
<sub>Reference ranges and aging clocks rarely model women's biology well. I want to change that.</sub>

</td>
<td valign="top" width="50%">

**Host, microbiome and environment**<br>
<sub>Host–microbe biology in skin (*Malassezia* and keratinocytes) and microbial community ecology.</sub>

**Biomedical AI that travels**<br>
<sub>Calibration, uncertainty and distribution shift, so models hold up outside the cohort they were fit on.</sub>

**Science anyone can explore**<br>
<sub>3D, XR and gesture interfaces that open computational biology to new people.</sub>

</td>
</tr>
</table>

### Selected work

| Project | Question | My contribution | Status |
| --- | --- | --- | --- |
| **PhenoAge transport** | Does a clinical aging clock stay calibrated at high altitude in an admixed population? | Built a 118-person cohort from 398 de-identified lab reports; R implementation checked against BioAge and Biolearn; bootstrap, permutation and Monte Carlo uncertainty. | MSc thesis, defended Dec 2026 · code private pending review |
| **[Moirai](https://moirai.uo.ar)** | How could a person's biomarkers evolve under different scenarios? | Original idea. Built the scientific engine in Python: PhenoAge verified against Levine 2018, Monte Carlo trajectories, percentile curves, tests. | Hackathon prototype, team of four · [demo](https://moirai.uo.ar) · [code](https://github.com/agustinbarrientos/moirai) |
| **[nomka](https://github.com/LauZulu/nomka)** | How similar are two metagenomes without aligning a single read? | Reimplemented Simka's k-mer distances; extended them to merge k-mers one SNP apart. | Course project · [code](https://github.com/LauZulu/nomka) |
| **[BioSign](https://biosign.vercel.app)** | Can Deaf students explore protein structure with no keyboard and no sound? | Built solo: hand gestures trigger AI agents over real PDB structures (TP53, LRRK2, amyloid-β). | Prototype · [demo](https://biosign.vercel.app) |
| **Skin host–microbe scRNA-seq** | How do keratinocytes respond to *Malassezia globosa*? | Seurat pipelines from QC to clustering; CellChat communication. CeMoP group, with an MIT MISTI internship. | Data under institutional agreement |

### Toolkit

<table align="center"><tr>
    <td align="center" width="84"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/r/r-original.svg" width="36" height="36" alt="R" /><br><sub>R</sub></td>
    <td align="center" width="84"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/python/python-original.svg" width="36" height="36" alt="Python" /><br><sub>Python</sub></td>
    <td align="center" width="84"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/java/java-original.svg" width="36" height="36" alt="Java" /><br><sub>Java</sub></td>
    <td align="center" width="84"><img src="https://cdn.simpleicons.org/gnubash/4EAA25" width="36" height="36" alt="Bash" /><br><sub>Bash</sub></td>
    <td align="center" width="84"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/azuresqldatabase/azuresqldatabase-original.svg" width="36" height="36" alt="SQL" /><br><sub>SQL</sub></td>
    <td align="center" width="84"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/linux/linux-original.svg" width="36" height="36" alt="Linux" /><br><sub>Linux</sub></td>
    <td align="center" width="84"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/git/git-original.svg" width="36" height="36" alt="Git" /><br><sub>Git</sub></td>
    <td align="center" width="84"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/rstudio/rstudio-original.svg" width="36" height="36" alt="RStudio" /><br><sub>RStudio</sub></td>
    <td align="center" width="84"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/jupyter/jupyter-original.svg" width="36" height="36" alt="Jupyter" /><br><sub>Jupyter</sub></td>
</tr></table>

| Domain | Tools and methods | Where I used them |
| --- | --- | --- |
| **Single-cell** | Seurat, Harmony, SingleR, CellChat, clusterProfiler, STARsolo, Terra.bio | Skin host–microbe scRNA-seq |
| **Sequencing and alignment** | HISAT2, Bowtie2, samtools, IGV, TPM normalization | RNA-seq and short-read alignment (Algorithms in Computational Biology); yeast pooled sequencing (Quantitative Biology) |
| **Sequence algorithms** | De Bruijn assembly, Burrows–Wheeler, k-mer indexing, hashing, dynamic programming | Algorithms in Computational Biology, in Java; nomka |
| **Microbiome** | QIIME 2, DADA2, SILVA, MAFFT, FastTree, alpha diversity | Microbial Ecology; CeMoP |
| **Systems biology** | Flux balance analysis, flux variability, dynamic FBA, COBRA | *E. coli* core model (Computational Tools) |
| **Statistics** | Bootstrap, permutation tests, Monte Carlo, mixed models (lme4), Bayesian models (brms), spatial statistics | MSc thesis; Quantitative Biology |
| **Compute** | Slurm, OpenMP, MPI, Dask | High-Performance Computing School; RNA-seq on the cluster |
| **Prototyping** | Next.js, 3Dmol.js, MediaPipe, Unity | BioSign, SmileSync |

### Leadership and STEM

- **President, IEEE Women in Engineering Uniandes (2025–26).** Led the chapter, including an immersive VR event where women in technology shared their paths.
- **Paying the hackathon forward.** After reaching the Founders Lab finals in 2025, I encouraged Uniandes' XR group, OASIS, to apply; four Uniandes students were selected from more than 1,100 applicants in 2026.
- **Co-founder, Young AI Leaders Bogotá** (ITU AI for Good network). Co-organized PresidencIA, Latin America's first youth-led presidential AI forum (~500 attendees), and co-led Build4Venezuela, a 72-hour humanitarian hackathon with 1,000+ builders in 10+ countries.
- **Recognition:** 3rd place, Hack-Nation 2026 · Finalist, Founders Lab, MIT Reality Hack 2025.

### How I work

I start from how the data were generated, because most errors are born there. I check every implementation against an independent reference, report uncertainty next to every estimate, and keep clinical data de-identified and out of public repositories. Before code, I was at the bench (human genetics, cell culture, microbiology) and in global oncology trials as a Clinical Data Manager at MSD.

### Let's collaborate

I'd like to hear from people working on aging and resilience, women's health, single-cell or microbiome analysis, metabolic models, or biomedical AI that has to hold up in new populations. Write to me in English or Spanish at **laura.zuluaga0712@gmail.com**.

<sub>Clinical and institutional work lives in private repositories under data-protection agreements. Public repositories use synthetic or open data. The console above is illustrative.</sub>
