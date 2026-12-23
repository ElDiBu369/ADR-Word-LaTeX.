# Author, Document and Reviewer (ADR)

**A comparison of two approaches to thesis preparation in higher education**

This repository contains the English analysis notebook for a semester-long study in Agronomy and Veterinary Medicine. Students prepared research proposals or final reports using the usual Microsoft Word workflow or a standardised LaTeX template in Overleaf. Both groups received guidance on research and on both tools.

The study separates the experience of authors, perceived document attributes and the work of reviewers. It does not measure scientific quality independently.

## Access and confidentiality

This repository is public and contains the English analysis notebook, supporting files, and documentation. The pseudonymised analysis workbook is provided separately and is not included here. Researchers may request access to it from the corresponding author using the contact details in the manuscript, subject to the study’s confidentiality conditions. The original questionnaires, classroom allocation register, individual review decisions, grades, rubrics, and revision logs are not included. Do not commit participant responses, identifying information, executed notebooks, or outputs produced from restricted data.

The repository contains code only. Access to the pseudonymised analysis workbook requires a separate request and is subject to the confidentiality conditions of the study. The original questionnaires, allocation register, individual review decisions, grades, rubrics and revision logs are excluded. Never commit response files, identifying details, executed notebooks or results from a restricted session.

## Run the analysis

1. Open `ADR_Word_LaTeX_EN.ipynb` in Google Colab or a local Jupyter session.
2. Leave `INPUT_MODE = "workbook"`. In Colab, choose the authorised copy of `LaText_Bases_Analisis.xlsx` when prompted. For a local session, put it in `private/` next to the notebook. The workbook must contain I1, I2, I3 and I1_I2.
3. Start with a fresh runtime and run the cells in order. The notebook checks group sizes, paired records, scale ranges, estimates and exported files. Assertions refer to this cohort.
4. Retrieve `ADR_Results.zip`. Keep the archive in the authorised environment. Clear all notebook outputs before saving any changes to the code.

For local execution install the scientific packages in a Python 3.12 environment with a Jupyter front end.

```bash
python -m pip install -r requirements.txt
```

The English labels summarise the questionnaire items. Spanish field names and response strings appear where the code matches the original inputs. The first four I1 prompts have numeric headers in the source dictionary. P03 and P04 retain those references.

## Analysis samples

| Source | Records | Purpose |
| --- | ---: | --- |
| I1 | 138 | Baseline experience, skills and self-efficacy |
| I2 | 96 | Post-test outcomes after removing 21 duplicate submissions |
| I1 linked to I2 | 88 | Adjusted and correlational analyses |
| I3 | 5 | Descriptive evaluations from four reviewers |

The study team verified every allocation against the classroom draw register outside the notebook. Eight pairs of reports disagreed about allocation. All eight were allocated to Word. Separately, 16 students reported using a different tool from the one allocated. All 96 post-test respondents contribute to the main analysis by verified allocation. Primary use provides a complementary comparison.

Follow-up was 36/72 in the Word group and 52/66 in the LaTeX group. Fifty baseline records had no matched post-test. Eight post-test records had no matched baseline. Reasons for discontinuation were not systematically recorded for each individual. No missing outcomes were imputed.

## Scope and outputs

The notebook reproduces the supplied statistical workbook. It covers scale consistency, item and score distributions, group comparisons, Holm corrections, effect sizes, bootstrap intervals, correlations, HC3 regression models and descriptive comparisons for the 80 respondents whose allocation matched their primary tool.

The results archive contains an Excel workbook with 42 tables, the same tables as CSV files, eight LaTeX fragments, six figures in PDF and PNG, and a guide. Seed 2026 is used for 19,999 permutations and 9,999 bootstrap replicates. The exported guide lists the package versions used at runtime.

This release covers the analyses in the original Colab. Additional manuscript analyses, including the 256 hypothetical allocation scenarios, programme interactions and weighted follow-up analyses, are outside this notebook.

### Optional import of original exports

Only the study team or other authorised users with the restricted inputs can use `INPUT_MODE = "raw"`. Supply I1.xlsx, I2.xlsx, I3.xlsx and the separate `review_decisions.json` file in the same private directory or upload them together when prompted. The decision file records duplicate selections, course label corrections, the eight confirmed allocations and the six course checks. It is unnecessary in workbook mode. The draw register remains outside the analysis environment.

New random study codes are generated in raw mode. The optional row-level workbook export is disabled by default. Avoid sharing notebook sessions, access links to private data or screenshots of participant records.
