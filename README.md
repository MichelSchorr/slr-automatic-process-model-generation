# Automatic Business Process Model Generation: A Systematic Literature Review (2020–2026)

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Release](https://img.shields.io/badge/Release-v1.0--tcc-blue.svg)](#how-to-cite)
[![Methodology](https://img.shields.io/badge/Methodology-Kitchenham_%26_Charters_(2007)-informational.svg)](#methodology-and-corpus-overview)

Open replication and audit package accompanying the Undergraduate Thesis (*Trabalho de Conclusão de Curso* — TCC) presented to the **Institute of Computing at the Federal University of Rio de Janeiro (IC-UFRJ)**[cite: 2589, 2593.5_2].

* **Author:** Michel Monteiro Schorr (IC-UFRJ)[cite: 2593.5_2]
* **Advisor:** Prof. Dr. Juliana Baptista dos Santos França (IC-UFRJ)[cite: 2593.5_2]
* **Year:** 2026[cite: 2593.5_2]

---

## Overview

This repository provides the full operational trail, raw bibliographic exports, screening logs, atomic extraction taxonomies, master dataset, and exhaustive analytical reports of a Systematic Literature Review (SLR) conducted according to Kitchenham and Charters (2007)[cite: 2589].

The review maps the technical and methodological evolution of **end-to-end automatic and semi-automatic business process model generation** between **2020 and 2026**, capturing both the classical data-driven/symbolic paradigm and the recent shift toward Large Language Models (LLMs)[cite: 2589]:

* **Initial records retrieved:** 1,973 (Scopus, ISI Web of Science, and EI Compendex)[cite: 2589, 2591]
* **Unique records post-deduplication:** 853
* **Included primary studies (`N`):** 57 peer-reviewed full papers[cite: 2590, 2592]
* **Extracted approaches (`M`):** 198 approach instances (57 *Main Proposed Approaches* + 141 variants, baselines, and intermediate pipelines)[cite: 2589, 2592]
* **Research Questions covered:** `RQ0` (Demographics & Bibliometrics) and `RQ1`–`RQ6` (Inputs & Preprocessing, Architectures/Automation/Technologies/Techniques, Output Notations & Formats, Business Domains, Empirical Evaluation & Scale, and Technical Limitations).

---

## Repository Structure and Traceability to the Thesis

```text
slr-automatic-process-model-generation/
├── README.md
├── LICENSE
├── CITATION.cff
├── .gitignore
├── 01_protocolo_e_busca/
│   ├── protocolo_slr_inicial.pdf
│   ├── registro_desvios_protocolo.md
│   ├── documentacao_busca_e_deduplicacao.pdf
│   ├── strings_busca_por_base.md
│   └── bibtex_bruto/
│       ├── scopus_export_781.bib
│       ├── scopus_faltantes_corrigidos_5.bib
│       ├── web_of_science_export_565.bib
│       ├── ei_compendex_export_01.bib
│       └── ei_compendex_export_02.bib
├── 02_selecao_prisma/
│   ├── documentacao_selecao_1A.pdf
│   ├── documentacao_selecao_1B.pdf
│   ├── documentacao_selecao_2.pdf
│   ├── planilha_triagem_selecao_1A_1B.xlsx
│   ├── planilha_elegibilidade_selecao_2.xlsx
│   └── tabela_artigos_evolucionarios.csv
├── 03_extracao/
│   ├── documento_guia_extracao_taxonomias.pdf
│   └── prompts_extracao_auditoria.md
├── 04_dados_e_analise/
│   ├── TCC_Analise_Mestre.xlsx
│   ├── extracao_todas_abordagens_198.csv
│   ├── extracao_abordagens_principais_57.csv
│   ├── guia_analise_dados.pdf
│   ├── guia_sintese_executiva.pdf
│   └── documentacao_analise_completa.pdf
└── 05_visualizacoes/
    ├── essenciais_tcc/
    └── suporte_apresentacao/
```[cite: 2589, 2590]

### Artifact Mapping by Thesis Chapter

| Folder / File | Content & Methodological Function | Linked Thesis Section |
| :--- | :--- | :--- |
| `README.md` & `LICENSE` | Repository index, dataset guide, and open licensing (`CC BY 4.0`). | Chapter 1 (Section 1.3) & References |
| `CITATION.cff` (`v1.0-tcc`) | Frozen citation metadata for the defense version of the package. | References |
| `01_protocolo_e_busca/` | Initial SLR protocol, log of protocol deviations, search documentation, exact boolean strings per database, and raw `.bib` exports. | Chapter 3 (3.1–3.2) & Chapter 4 (4.1.1)[cite: 2591] |
| `02_selecao_prisma/` | Operational logs for Stages 1A, 1B, and 2, complete screening spreadsheets with citation counts and `CI`/`CE` justifications, and the mapping of the 9 evolutionary studies (5 lineages). | Chapter 3 (3.3), Chapter 4 (4.1.2–4.1.4) & Appendices A–B[cite: 2591] |
| `03_extracao/` | Complete extraction manual (180 pp.) with atomic taxonomy definitions, boundary rules (*Zero Inference*, *Real Action vs. Discourse*, *Execution > Promise*), and structured prompts. | Chapter 3 (3.4) & Chapter 4 (4.1.5)[cite: 2591] |
| `04_dados_e_analise/` | Master workbook (`TCC_Analise_Mestre.xlsx`) with the cleaned extraction sheet (`198` rows), analytical tabs (`RQ0`–`RQ6` and sensitivity checks), clean `.csv` exports, analysis guides, and the full analytical report (182 pp.). | Chapter 3 (3.4), Chapter 4 (4.1.5–4.8) & Chapter 5[cite: 2592] |
| `05_visualizacoes/` | High-resolution charts exported from the analytical sheets, split between figures embedded in the thesis (`essenciais_tcc/`) and supplementary slides (`suporte_apresentacao/`). | Chapter 4 (4.2–4.8)[cite: 2592] |

---

## How to Use the Dataset

1. **Quick Tabular Inspection (`.csv`):**
   * Use `04_dados_e_analise/extracao_abordagens_principais_57.csv` to inspect the official primary universe (`N = 57`, one *Main Proposed Approach* per included paper)[cite: 2589, 2592].
   * Use `04_dados_e_analise/extracao_todas_abordagens_198.csv` to inspect all `M = 198` extracted pipelines, including author variants, baselines, and intermediate steps[cite: 2589, 2592].
2. **Full Formulas & Cross-Tabulations (`.xlsx`):**
   * Open `04_dados_e_analise/TCC_Analise_Mestre.xlsx` in Excel, LibreOffice Calc, or Google Sheets to audit the deterministic matrix formulas, exploded multi-value tables, and temporal sensitivity checks (`2020–2025` vs. `2026`)[cite: 2589, 2592].
3. **Taxonomy Definitions & Audit Trail:**
   * Consult `03_extracao/documento_guia_extracao_taxonomias.pdf` for the exact inclusion boundaries of every atomic tag and literal evidence trace (`evidencias_literais`)[cite: 2589, 2591, 2592].

---

## Privacy & Copyright Notice

In compliance with publisher copyright agreements and CAPES/UFRJ institutional access terms, **full-text PDF files of the reviewed primary studies (`109` downloaded / `57` included) are not redistributed in this repository**[cite: 2592]. All bibliographic identifiers (titles, authors, venues, years, and DOIs) are provided in `02_selecao_prisma/` and in Appendices A and B of the thesis so that any researcher can retrieve the original documents directly from the respective publishers[cite: 2591, 2592].

---

## How to Cite

If you use this dataset, taxonomy manual, or analytical reports in your work, please cite the frozen release **`v1.0-tcc`** using the **"Cite this repository"** button on GitHub (powered by `CITATION.cff`) or the BibTeX entry below:

```bibtex
@misc{schorr2026slr_bpm,
  author       = {Schorr, Michel Monteiro},
  title        = {Automatic Business Process Model Generation: A Systematic Literature Review (2020--2026) -- Replication Package},
  year         = {2026},
  version      = {v1.0-tcc},
  publisher    = {GitHub},
  institution  = {Instituto de Computação, Universidade Federal do Rio de Janeiro (IC-UFRJ)},
  url          = {[https://github.com/](https://github.com/)<seu-usuario>/slr-automatic-process-model-generation}
}