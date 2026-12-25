<div align="center">

# Turing Biotech

Computational biology and genomics pipelines, built to run on real patient and cohort data.

[![public repos](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Forgs%2FTuring-Biotech&query=public_repos&label=repos&style=flat-square&color=00779a)](https://github.com/orgs/Turing-Biotech/repositories)
[![since](https://img.shields.io/badge/Since-2026-00779a?style=flat-square)](https://github.com/Turing-Biotech)
[![maintained by artefaritaKuniklo](https://img.shields.io/badge/maintained%20by-artefaritaKuniklo-2b7489?style=flat-square&logo=github&logoColor=white)](https://github.com/artefaritaKuniklo)
[![profile views](https://komarev.com/ghpvc/?username=Turing-Biotech&color=blue)](https://komarev.com/)

</div>

<br/>

## 🧬 Selected work

Analysis of published and in-house cohorts. Each line is an original project (not a fork):

- [**LUAD-Pembrolizumab-Resistance-scRNAseq**](https://github.com/Turing-Biotech/LUAD-Pembrolizumab-Resistance-scRNAseq): single-cell re-analysis of lung adenocarcinoma under pembrolizumab. Peripheral T-cell reprogramming driven by actin remodeling and suppressive cell-to-cell communication in resistant tumors. R.
- [**canis-breed-classification**](https://github.com/Turing-Biotech/canis-breed-classification): dog breed recognition web app (Solid.js 2.0 + FastAPI). Wraps a two-stage ResNet18 on Stanford Dogs at 77.83% top-1 / 97.00% top-5, with temperature-calibrated confidence (ECE 0.173 → 0.014).
- [**R03.Skin-Aging-Frontend**](https://github.com/Turing-Biotech/R03.Skin-Aging-Frontend): SolidJS frontend for skin-microbiome age prediction. Import a sample or a local abundance table, run a local mock prediction, export results; data stays in the browser.
- [**esophageal-cancer-single-cell-analysis**](https://github.com/Turing-Biotech/esophageal-cancer-single-cell-analysis): scaffolding for esophageal cancer scRNA-seq. Structure in place, methods in progress.

## 📌 Pinned

<a href="https://github.com/Turing-Biotech/LUAD-Pembrolizumab-Resistance-scRNAseq"><picture><source media="(prefers-color-scheme: dark)" srcset="https://github-stats-extended.vercel.app/api/pin?username=Turing-Biotech&repo=Turing-Biotech%2FLUAD-Pembrolizumab-Resistance-scRNAseq&show_owner=true&description_lines_count=3&theme=github_dark"><img alt="LUAD-Pembrolizumab-Resistance-scRNAseq" src="https://github-stats-extended.vercel.app/api/pin?username=Turing-Biotech&repo=Turing-Biotech%2FLUAD-Pembrolizumab-Resistance-scRNAseq&show_owner=true&description_lines_count=3&theme=shadow_blue"></picture></a>
<a href="https://github.com/Turing-Biotech/canis-breed-classification"><picture><source media="(prefers-color-scheme: dark)" srcset="https://github-stats-extended.vercel.app/api/pin?username=Turing-Biotech&repo=Turing-Biotech%2Fcanis-breed-classification&show_owner=true&description_lines_count=3&theme=github_dark"><img alt="canis-breed-classification" src="https://github-stats-extended.vercel.app/api/pin?username=Turing-Biotech&repo=Turing-Biotech%2Fcanis-breed-classification&show_owner=true&description_lines_count=3&theme=shadow_blue"></picture></a>
<a href="https://github.com/Turing-Biotech/R03.Skin-Aging-Frontend"><picture><source media="(prefers-color-scheme: dark)" srcset="https://github-stats-extended.vercel.app/api/pin?username=Turing-Biotech&repo=Turing-Biotech%2FR03.Skin-Aging-Frontend&show_owner=true&description_lines_count=3&theme=github_dark"><img alt="R03.Skin-Aging-Frontend" src="https://github-stats-extended.vercel.app/api/pin?username=Turing-Biotech&repo=Turing-Biotech%2FR03.Skin-Aging-Frontend&show_owner=true&description_lines_count=3&theme=shadow_blue"></picture></a>

## 🧰 Pipelines

Forked from [nf-core](https://nf-co.re/) and adapted as the analysis backbone for the work above:

| Pipeline | Modality |
|---|---|
| [rnaseq](https://github.com/Turing-Biotech/rnaseq) | RNA-seq. STAR / HISAT2 / Salmon, gene & isoform counts + QC |
| [atacseq](https://github.com/Turing-Biotech/atacseq) | ATAC-seq. Peak calling + QC |
| [cutandrun](https://github.com/Turing-Biotech/cutandrun) | CUT&RUN / CUT&TAG. QC, spike-ins, IgG control, peaks |
| [sarek](https://github.com/Turing-Biotech/sarek) | WGS / targeted. Germline & somatic variant calling + annotation |

## 🛠 Stack

Nextflow · R · Python · Solid.js 2.0 · FastAPI · PyTorch · Vite · Vercel

---

<details>
<summary><b>About &amp; disclaimer</b></summary>

A small bioinformatics group (China) sharing the pipelines and cohort re-analyses it builds for oncology and immunology. Repos here are research and engineering artifacts: methods are documented per repo, but they are not clinical decision-support and nothing here should be read as medical advice. nf-core forks are published for reference and adaptation, with upstream attribution preserved.

</details>
