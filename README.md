# Predicting Five-Year Mortality in the METABRIC Breast Cancer Cohort

[![Deploy notebook to GitHub Pages](https://github.com/arunkulkarni95/602-project/actions/workflows/deploy-pages.yml/badge.svg)](https://github.com/arunkulkarni95/602-project/actions/workflows/deploy-pages.yml)

This repository contains the DATA 602 final group project. The final tutorial
uses the METABRIC breast-cancer cohort to study which baseline clinical and
tumor characteristics are associated with death within five years and whether
those characteristics support useful prediction. The target uses overall
survival and includes deaths from any cause.

## Approved dataset change

Checkpoints 1 and 2 used Kaggle's
[*Colorectal Cancer Global Dataset & Predictions*](https://www.kaggle.com/datasets/ankushpanday2/colorectal-cancer-global-dataset-and-predictions).
During exploratory analysis, the team found unusually uniform
feature distributions, negligible relationships among clinically related
variables, and inconsistencies between the survival and mortality fields.
These findings raised concerns about the data's origin and suitability for
modeling. Professor Alam approved switching to another cancer-related dataset
for Checkpoint 3. We chose the METABRIC breast cancer clinical dataset from
cBioPortal because it has published cohort documentation and recorded follow-up.
The final tutorial repeats data curation, EDA, and modeling with METABRIC. The
original notebook remains in the repository as the record of Checkpoint 2.

## Team

- Arun Kulkarni
- Aurindom Mahanti
- Giriprasad Radhakrishnan
- Samir Sayed

## Data source

The project uses the patient- and sample-level clinical tables from the
[cBioPortal METABRIC study](https://www.cbioportal.org/study/summary?id=brca_metabric),
pinned to cBioPortal DataHub commit
[`9b965f2`](https://github.com/cBioPortal/datahub/commit/9b965f24060360bafdb7fcb745e56099a00c668b)
for reproducibility. Local copies of the two clinical TSV files are stored in
[`data/`](data/), and the notebook loads those files directly. Their original
download URLs and SHA-256 checksums are recorded in `data/README.md`.

The primary cohort paper is:

> Curtis et al. (2012), *The genomic and transcriptomic architecture of 2,000
> breast tumours reveals novel subgroups*, Nature 486, 346-352.
> https://doi.org/10.1038/nature10983

## Repository contents

- `Checkpoint_3_Final_Tutorial.ipynb` - source of truth for the final tutorial.
- `data/` - pinned METABRIC patient and sample clinical tables plus provenance.
- `CHECKPOINT_3_WORKPLAN.md` - team members and assigned tasks.
- `report.tex` - local report source, including the dataset change, methods, results,
  conclusions, and contribution page. The report loads its images from `figures/`.
- `Checkpoint_2_Preprocessing_EDA_SummaryStatistics.ipynb` - preserved original
  Checkpoint 2 submission and the data-quality evidence motivating the switch.
- `requirements.txt` - dependency ranges for manually running the analysis.

## Setup

For a manual analysis run, use Python 3.13.1. The saved final run records pandas
3.1.2 and NumPy 2.5.5. The notebook uses seed 42 for its random steps.
To rerun the archived Checkpoint 2 notebook, use pandas 3.x; its text-column
selection fails with pandas 2.2.2.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
jupyter notebook Checkpoint_3_Final_Tutorial.ipynb
```

Manually running the notebook refreshes its results. Save the outputs and check
them against the report before publishing.

## Published tutorial

The saved notebook outputs are published at
[https://arunkulkarni95.github.io/602-project/](https://arunkulkarni95.github.io/602-project/).
Every push to `main`, including a pull-request merge, exports and deploys the
saved outputs without rerunning the analysis. CI uses Python 3.13 and
nbconvert 7.18.0 for HTML rendering.

To produce the same page locally, run:

```powershell
jupyter nbconvert --to html Checkpoint_3_Final_Tutorial.ipynb --output index.html --output-dir docs
```
