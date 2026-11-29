# CRISPR Systems and Artificial Intelligence

## Technical Frontiers, Therapeutic Applications, and Sociotechnical Governance

**Miguel Moreno-Muñoz** · University of Granada  
[![ORCID](https://img.shields.io/badge/ORCID-0000--0002--0746--9587-a6ce39?logo=orcid&logoColor=white)](https://orcid.org/0000-0002-0746-9587)

[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc-sa/4.0/)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.19136685.svg)](https://doi.org/10.5281/zenodo.19136685)
[![Deploy: Vercel](https://img.shields.io/badge/deploy-Vercel-black?logo=vercel)](https://crispr-ai-chi.vercel.app/)
[![Deploy: Netlify](https://img.shields.io/badge/deploy-Netlify-00C7B7?logo=netlify)](https://crispr-ai.netlify.app/)
[![Deploy: Cloudflare](https://img.shields.io/badge/Cloudflare-crispr--ai-F38020?logo=cloudflare)](https://crispr-ai.utilizas.workers.dev/)

<details>
<summary><strong>Cover</strong></summary>
<br>
<p align="left">
  <img src="og-cover.png" alt="Monograph cover" width="400">
</p>
</details>

---

## Overview

This repository contains the **rendered HTML output** of an academic monograph examining the convergence of CRISPR-based genome editing and artificial intelligence — from molecular mechanism to clinical application to sociotechnical governance.

The monograph (~58,000 words, 384+ bibliographic entries) was authored by Miguel Moreno-Muñoz at the Universidad de Granada as a contribution to several active Horizon Europe and nationally funded research programmes. It is structured as a [Quarto Book](https://quarto.org/docs/books/) rendered to HTML.

> **Note on repository contents.** This repository hosts the **pre-rendered site** (the `_output/` build artefact) for static deployment. It does not include the Quarto source files (`.qmd`) or the R code used during authoring; the bibliography is provided as `references.bib`. The archival package is deposited on [Zenodo](https://doi.org/10.5281/zenodo.19136685).

---

## Structure

The monograph is organised in three parts across nine chapters:

### Part I — Technical Foundations

| Ch. | Title |
|:----|:------|
| 1 | CRISPR Architectures: From Cas9 to Epigenome Editors |
| 2 | AI for Guide RNA Design and Off-Target Prediction |
| 3 | AI-Driven Optimisation of Editing Outcomes |

### Part II — Therapeutic Applications

| Ch. | Title |
|:----|:------|
| 4 | Genetic Rare Diseases as Therapeutic Targets for CRISPR-AI |
| 5 | The Clinical Pipeline: From Bench to Bedside |
| 6 | AI Across the Therapeutic Pipeline |

### Part III — Governance and Prospective Analysis

| Ch. | Title |
|:----|:------|
| 7 | Regulatory Frameworks for Gene Editing in Europe and Beyond |
| 8 | Bioethics and STS: Autonomy, Justice, and Sociotechnical Imaginaries |
| 9 | Prospective Scenarios 2026–2030 |

Each Part closes with a *Sociotechnical Interlude* connecting the preceding technical material to broader questions of governance, equity, and epistemic authority.

---

## Deployment

The rendered site is deployed as a static HTML book to:

- **Vercel**: [https://crispr-ai-chi.vercel.app](https://crispr-ai-chi.vercel.app/)
- **Netlify**: [https://crispr-ai.netlify.app](https://crispr-ai.netlify.app/)
- **Cloudflare**: [https://crispr-ai.utilizas.workers.dev/](https://crispr-ai.utilizas.workers.dev/)
- **GitHub Pages**: [https://utilizas.github.io/crispr-ai/](https://utilizas.github.io/crispr-ai/)

All four platforms serve the contents of this repository directly. No build step is required — the HTML is pre-rendered.

### Local preview

To serve the site locally:

```bash
# Any static file server will work
npx serve .
# or
python3 -m http.server 8000
```

Then open `http://localhost:8000` (or the port indicated) in your browser.

---

## Connected research programmes

This monograph contributes to the following funded projects:

| Project | Programme | Grant | Chapters |
|:--------|:----------|:------|:---------|
| **PREDI-LYNCH** | Horizon Europe, Mission on Cancer | 101213916 | 4, 6 |
| **LATE-AYA / PredictAYA** | Horizon Europe | 101214879 | 6 |
| **GRIFOLS-2024** | UGR–Grifols | — | 7, 8 |
| **GRIFOLS-2022** | UGR–Grifols | — | 8 |
| **AUTAI** | MCIN/AEI | PID2022-137953OB-I00 | 8 |

The work also connects to the **EARLYSCAN** cluster (PREDI-LYNCH + SHIELD + DISARM), a Horizon Europe initiative for early detection of heritable cancers.

---

## Authorship and methodology

**Author of record**: Miguel Moreno-Muñoz · Universidad de Granada · [ORCID 0000-0002-0746-9587](https://orcid.org/0000-0002-0746-9587)

This monograph was produced through a **hybrid human–AI collaboration**, documented transparently in the preface. The division of labour was as follows:

- **Conceptual direction, STS/bioethics framework, editorial decisions, and final validation**: Miguel Moreno-Muñoz (UGR).
- **Practical recommendations for experimental verification of CRISPR systems (Part I), identification of preprints and grey literature**: predoctoral collaborators with direct laboratory experience in biomedical CRISPR applications.
- **Literature synthesis, argumentative architecture, academic prose drafting (British English), R/ggplot2 code generation, bibliography construction, and longitudinal document coherence**: Claude (Anthropic; models: Claude Sonnet 4.6 and Claude Opus 4.6).

All bibliographic entries were independently verified by a human collaborator. Entries whose exact data could not be confirmed were tagged `[PENDIENTE VERIFICACIÓN]` and resolved before publication. A lexical audit (R script) was applied across all nine chapters to identify and revise formulaic connectors, overrepresented lexical items, and structural inconsistencies.

The methodology is described in full in the monograph's preface. The use of AI as a collaborative tool is a deliberate methodological choice aligned with emerging norms for responsible AI-assisted scholarship.

---

## Citation

> Moreno-Muñoz, M. (2026). *CRISPR systems and artificial intelligence: Technical frontiers, therapeutic applications, and sociotechnical governance*. Zenodo. https://doi.org/10.5281/zenodo.19136685

```bibtex
@book{morenomunoz2026crispr,
  author    = {Moreno-Mu{\~n}oz, Miguel},
  title     = {{CRISPR Systems and Artificial Intelligence: Technical Frontiers, Therapeutic Applications, and Sociotechnical Governance}},
  year      = {2026},
  month     = mar,
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.19136685},
  url       = {https://doi.org/10.5281/zenodo.19136685},
  note      = {Quarto Book, HTML edition}
}
```

A machine-readable citation is also available via **Cite this repository** (generated from `CITATION.cff`).

---

## Archival deposit

The complete project archive — including `references.bib` and rendered outputs — is preserved on Zenodo:

> **DOI**: [10.5281/zenodo.19136685](https://doi.org/10.5281/zenodo.19136685)

The Zenodo deposit constitutes the version of record for archival and reproducibility purposes.

---

## Licence

This work is licensed under [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0)](https://creativecommons.org/licenses/by-nc-sa/4.0/).  
You are free to share and adapt this material for non-commercial purposes, provided you give appropriate credit, indicate any changes made, and distribute derivative works under the same licence.  

© 2026 Miguel Moreno-Muñoz. 
