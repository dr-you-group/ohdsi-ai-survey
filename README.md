# ohdsi-ai-survey

A pre-specified, cross-sectional survey of the OHDSI community examining (1) how the community positions itself on data standardization under foundation-model pressure, and (2) how it perceives OHDSI infrastructure's capacity to mitigate known medical-AI failure modes.

> **Status:** Data collection closed November 2026 (N = 107 complete responses).
> Analysis complete; primary manuscript in preparation.

---

## Overview

| | |
|---|---|
| **Study type** | Cross-sectional online survey (pre-specified) |
| **Primary question** | Does data standardization still matter in the era of foundation models? How does the OHDSI community position itself — and where is it internally divided? |
| **Secondary question** | Across four medical-AI failure modes within OHDSI's structural scope, which does the community perceive its infrastructure as best positioned to mitigate? |
| **Population** | Active or recent OHDSI community members |
| **Sample** | N = 107 complete responses (recruited June–November 2026) |
| **Protocol deposition** | This GitHub repository (version-controlled). The study was not registered on an external pre-registration platform; hypotheses and analytic plan are therefore referred to as "pre-specified" rather than "pre-registered." |
| **Ethics approval** | Severance Hospital IRB, Yonsei University Health System (IRB No. 4-2026-1729), with waiver of written informed consent |
| **Contact** | Jiwon Um (jiwonum126@yuhs.ac), Yonsei University College of Medicine |

---

## Repository structure

```
.
├── protocol/
│   ├── OHDSI_AI_Survey_Protocol_v1.0.docx     # Initial public release
│   ├── OHDSI_AI_Survey_Protocol_v1.1.docx     # (if present)
│   ├── OHDSI_AI_Survey_Protocol_v1.2.docx     # Amendments 1–3
│   └── OHDSI_AI_Survey_Protocol_v1.3.docx     # Amendments 4–6 (current)
├── instrument/
│   └── OHDSI_AI_Survey_Instrument_v1.0.docx   # Survey instrument (English)
├── analysis/                                   # (adjust if structure differs)
│   ├── code/                                   # Analysis scripts (Python)
│   └── data/                                   # De-identified merged dataset
├── figures/                                    # (optional; manuscript figures)
├── CHANGELOG.md                                # Version history
└── README.md
```

> *Adjust this tree to match the actual repository contents at the time of commit.*

---

## Versioning

Semantic versioning (`MAJOR.MINOR`):

- **MAJOR** — substantive changes to research questions, hypotheses, or analysis plan (anything affecting the pre-specified analysis)
- **MINOR** — wording, formatting, clarification, or instrument trimming that does not alter measured constructs

All changes are logged in [`CHANGELOG.md`](CHANGELOG.md). The version active at the start of recruitment is tagged as a GitHub Release and treated as the frozen reference for the pre-specified analyses.

| Version | Date | Summary |
|---|---|---|
| v1.0 | 2026-05 | Initial public release: protocol, instrument, and analysis plan |
| v1.1 | 2026-05-06 | Instrument trimming: removed ancillary measurement items (E-1 pursuit-direction Likert, F-2 limitations ranking, F-3 challenges Likert) that were not part of pre-specified hypotheses. Core items (Sections C and D) unchanged. Administrative notes consolidated into protocol. |
| v1.2 | 2026-10-21 | Amendments 1–3: sample size closure; H3 downgraded to exploratory (unadjusted Kruskal–Wallis); H1 test specification clarified (reported against both 3.5 and 3.0) |
| v1.3 | 2026-11-10 | Amendments 4–6: recruitment extension beyond June 2026 close (final N = 107, closed November 2026); IRB approval recorded (§5); Patrick Ryan and George Hripcsak added as co-investigators |

---

## Key design decisions

- **Standardization tension is the primary inquiry.** The study asks whether OMOP-style data standardization remains a trust mechanism or becomes a legacy cost under foundation-model pressure (LLMs processing unstructured notes, multimodal data, schema-flexible learning). Medical-AI failure modes (drawing on Müller et al., 2026) serve as a complementary lens.

- **Descriptive-first analysis.** Response distributions are reported in full to retain shape information. Subgroup comparisons (by AI-integration level, region, role, tenure) use standard non-parametric tests where cell sizes permit; we report effect sizes and confidence intervals rather than relying solely on multiplicity correction.

- **Within-community divergence over aggregate endorsement.** Because the OHDSI community is, by definition, committed to standardization, aggregate agreement on affirmation-direction items is expected and is not treated as independent evidence for the value of standardization. The analytic focus is on *where the community is divided*.

- **Positioned among prior community surveys.** This study extends prior measurement of clinical-community AI sentiment (e.g., AMA Augmented Intelligence Research) and global expert AI failure-mode assessments (Müller et al., 2026) into a community that has not been similarly examined: the technical builders and maintainers of the data infrastructure underlying medical AI.

- **Selection bias acknowledged by design.** Acknowledged explicitly as the first pre-specified limitation.

---

## How to cite

**Protocol:**

> Um J, You SC. *OHDSI in the Era of Medical AI: A Global Community Survey (Study Protocol, v1.3).* 2026. https://github.com/dr-you-group/ohdsi-ai-survey

**Primary paper** (in preparation):

> Um J, …, Hripcsak G, You SC. *Attitudes toward data standardization in the foundation-model era: a survey of OHDSI collaborators.* JAMIA Brief Report (in preparation, 2026).

---

## License

- Protocol, instrument, supplementary materials, and documentation: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- Analysis code: [MIT](https://opensource.org/licenses/MIT)

---

## Acknowledgements

We thank the OHDSI community members who participated in the survey. Special thanks to Yong Qi Zheng for translating the questionnaire into Chinese and to Professor Feng Sun for reviewing the translation. We also acknowledge the developers and maintainers of OHDSI's open-source tools and infrastructure.

This study draws on Müller et al. (2026) for its medical-AI failure-mode taxonomy and on the AMA Augmented Intelligence Research (2024) for the precedent of community-scale AI-sentiment measurement. It builds on community-wide reflections shared in the OHDSI 2025 Year-in-Review by Patrick Ryan.
