# Author–Document–Reviewer (ADR)

## Document preparation strategies with Word and LaTeX in higher education

This repository provides the statistical analysis code and supporting documentation for a semester-long study conducted at the Universidad Técnica de Ambato, Ecuador, involving undergraduate students in Agronomy and Veterinary Medicine.

The study compared two document preparation strategies during the development of undergraduate research proposals and final research reports.

- **Conventional strategy.** Microsoft Word following the usual document preparation procedures.
- **Standardised strategy.** LaTeX in Overleaf using templates adapted to institutional requirements and automated document formatting.

Students in both groups received academic guidance and attended joint instructional sessions covering the features and configuration of both tools.

The study examines differences associated with the implementation of these strategies under authentic educational conditions.

## Conceptual framework

The Author–Document–Reviewer (ADR) framework distinguishes three complementary dimensions of academic document preparation.

| Dimension | Scope |
|---|---|
| Author | Prior experience, baseline skills, self-efficacy, perceived difficulty, efficiency, autonomy, satisfaction, technological adaptation and future tool preference |
| Document | Perceived formal and academic quality, organisation, consistency and compliance with institutional formatting requirements |
| Reviewer | Perceived compliance, readability, correction requirements, ease of review and preferences for future document assessment |

The framework examines whether the perceived benefits and difficulties associated with document preparation vary across these dimensions.

Document quality and review requirements were assessed through participant perceptions. The study does not establish objective differences in scientific quality or equivalence between the strategies.

## Repository contents

| File | Description |
|---|---|
| `ADR_Word_LaTeX.ipynb` | Statistical analysis notebook in English |
| `requirements.txt` | Python package versions used to verify the analysis |
| `README.md` | Study context, analytical procedures and reproducibility instructions |

## Study data

Three questionnaires provided the analytical data.

| Instrument | Records | Description |
|---|---:|---|
| I1 | 138 | Baseline student questionnaire |
| I2 | 96 | Post-test student questionnaire after removal of 21 duplicate submissions |
| I1–I2 | 88 | Individually linked baseline and post-test records |
| I3 | 5 | Evaluations provided by four lecturers |

Students were allocated through a classroom draw. The research team verified all allocations against the original draw register during data preparation.

Eight students reported inconsistent allocations across the baseline and post-test questionnaires. The draw register confirmed allocation to Word in all eight cases.

Separately, 16 post-test respondents reported primarily using a tool different from their allocated strategy.

The main analysis uses verified allocation. Complementary analyses use the primary tool reported by each student.

### Follow-up

| Indicator | Word | LaTeX |
|---|---:|---:|
| Baseline participants | 72 | 66 |
| Linked participants | 36 | 52 |
| Participants without linked follow-up | 36 | 14 |
| Retention | 50.00% | 78.79% |

Eight post-test respondents had no linked baseline record.

Individual reasons for discontinuation were not systematically recorded. Supplementary analyses examine differential follow-up and the sensitivity of selected outcomes to alternative assumptions about missing responses.

## Data access and confidentiality

The analysis code is intended for public scientific inspection.

Access to the pseudonymised analysis workbooks is restricted. Researchers may request access from the corresponding author using the contact details provided in the manuscript. Requests are subject to the confidentiality requirements of the study.

Original questionnaire exports, the classroom allocation register, individual validation decisions, grades, assessment rubrics and institutional revision records are subject to confidentiality restrictions.

Researchers should use an authorised computing environment and keep participant-level data, executed notebooks and restricted working files private.

## Reproducing the analysis

The notebook is designed for Google Colab.

### Required input

One authorised analysis workbook is required. Both versions are supported.

- `LaText_Bases_Analisis.xlsx`
- `LaText_Bases_Analisis_v2.xlsx`

The workbook must retain its original structure, worksheet names and variable definitions.

The analysis starts from the processed datasets. Private data preparation, record linkage and individual verification correspond to Phase I of the research workflow.

The original section numbering is retained for traceability.

### Execution

1. Open `ADR_Word_LaTeX.ipynb` in Google Colab.
2. Start a fresh Python 3 runtime.
3. Select **Runtime → Run all**.
4. When prompted in Section 11.1, upload one authorised analysis workbook.
5. Allow all statistical analyses and validation checks to finish.
6. Download `LaText_Full_Results.zip` through the final code cell.

The notebook validates sample sizes, record linkage, allocation, questionnaire structure and exported results.

These validation checks are specific to the study cohort.

Spanish variable names and response categories are retained where required for compatibility with the original questionnaires and processed workbooks.

## Analytical workflow

| Section | Analysis |
|---|---|
| 11 | Sample characteristics, allocation and follow-up |
| 12 | Baseline experience, skills and self-efficacy |
| 13 | Student post-test outcomes |
| 14 | Reviewer assessments |
| 15 | Internal consistency |
| 16 | Construction of analytical scores |
| 17 | Statistical diagnostics |
| 18 | Group comparisons and multiple-testing corrections |
| 19 | Effect sizes and confidence intervals |
| 20 | Supplementary and sensitivity analyses |
| 21 | Statistical reporting, figures and validated exports |

### Supplementary analyses

The notebook includes the following analyses.

- Baseline balance and differential follow-up.
- Retention models and standardised predictions.
- Weighting and hypothetical missing-outcome scenarios.
- Reliability intervals and response-pattern assessment.
- Alternative item and score specifications.
- Associations between perceived adaptation and future tool preference.
- Sequential covariate adjustment.
- Interactions between document preparation strategy and degree programme.
- Ordinal regression and proportionality diagnostics.
- Exhaustive sensitivity analysis across 256 hypothetical classifications of the eight discrepant allocation declarations.
- Descriptive cross-checks and an empirical application of the ADR framework.

The hypothetical allocation scenarios assess sensitivity to alternative classifications. The verified classroom allocation remains the reference classification.

### ADR application

Section 20.13 examines the relationship between the perceived difficulty of applying institutional formatting requirements (I2, P03) and the perceived assistance provided by the document preparation tool (I2, P13).

The analysis combines both strategies within each reported difficulty category.

Reviewer assessments are summarised separately at the evaluation level. Individual student responses are not linked to individual reviewer assessments.

### Reproducibility considerations

The sensitivity analysis involving item P17 uses aggregate statistics obtained from the original post-test responses.

Section 20.9 documents the group sizes, sums and sums of squares required to reproduce the alternative efficiency comparison.

Independent verification of these aggregate inputs requires access to the restricted original responses.

The public analytical workflow begins after data preparation and individual allocation verification.

## Statistical procedures

The analytical procedures include descriptive statistics, internal consistency assessment, parametric and non-parametric comparisons, permutation tests, effect sizes, bootstrap confidence intervals, Spearman correlations and regression models.

Holm adjustments are applied within the specified families of comparisons.

The analysis uses a significance threshold of 0.05 and nominal 95% confidence intervals.

Randomised procedures use the following settings where applicable.

| Parameter | Value |
|---|---:|
| Statistical random seed | 2026 |
| Effect size random seed | 2026 |
| Monte Carlo permutations | 19,999 |
| Bootstrap replicates | 9,999 |

The reference software environment is documented in `requirements.txt`.

The exported analysis guide records the main software versions used during execution.

## Generated results

Successful execution produces the archive `LaText_Full_Results.zip`.

| Output | Files |
|---|---:|
| Reference Excel workbook containing 42 worksheets | 1 |
| Supplementary Excel workbook containing 28 worksheets | 1 |
| CSV tables | 42 |
| LaTeX table fragments | 8 |
| Six figures in PDF and PNG formats | 12 |
| Analytical and software environment guide | 1 |
| **Total** | **65** |

The supplementary workbook contains the analyses described in Sections 20.6–20.12. The archive guide includes the additional descriptive checks from Section 20.13.

The generated archive contains aggregate results. Researchers should review all outputs for confidentiality before any external distribution.

## Interpretation

The findings concern the implementation of two document preparation strategies within a specific higher education setting.

Differences in baseline experience, differential follow-up, changes in primary tool use and the limited number of reviewer evaluations should be considered when interpreting the results.

The ADR framework provides a conceptual structure for examining the relationship between author experience, perceived document attributes and reviewer requirements.

## Research affiliation

Universidad Técnica de Ambato  
Faculty of Agricultural Sciences  
Ecuador

## Contact

Scientific enquiries and requests for access to the restricted analytical data should be addressed to the corresponding author identified in the manuscript.
