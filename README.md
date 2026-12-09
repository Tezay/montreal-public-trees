# Montreal Public Trees: Predicting the Trunk Diameter

Group project for MOD10 Introduction to Machine Learning (Concordia Continuing Education, Fall 2026), by CUPILLARD Eliot, DENOUAL Romain and ROY-NOUGUIER Erwann.

Can we predict the trunk diameter (DHP) of a Montreal public tree from its species, location and age? We use the City of Montreal public trees inventory (334,460 trees after cleaning) and compare a linear regression with KNN regression. We also look for groups of trees with K-Means and hierarchical clustering.

- Report: [reports/final_report.pdf](reports/final_report.pdf) (source: [final_report.md](reports/final_report.md))
- Full pipeline, from the raw file to the results: [notebooks/final_project.ipynb](notebooks/final_project.ipynb)

## Main results

| Model | 5-fold CV R² | Test R² | Test RMSE | R² on a new borough |
|---|---|---|---|---|
| Baseline (mean DHP) | | 0.000 | 22.0 | |
| Linear regression | 0.604 | 0.605 | 13.8 | 0.571 |
| KNN regression (k = 5) | 0.759 | 0.765 | 10.7 | 0.456 |

KNN is the most accurate on boroughs it has seen. The linear regression holds better on a new borough and is easy to read. Both models underestimate the biggest trees.

## Setup

```bash
git clone git@github.com:Tezay/montreal-public-trees.git
cd montreal-public-trees
conda env create -f environment.yml
conda activate mod10
```

The notebooks download the dataset from Zenodo on the first run. See [data/README.md](data/README.md).

If conda raises `CondaToSNonInteractiveError`, accept the channel terms with the `conda tos accept` commands it prints. On the lab computers, first run `conda config --add envs_dirs "%USERPROFILE%\conda-envs"`.

Run `notebooks/final_project.ipynb` top to bottom (Restart & Run All). It takes about 10 minutes, mostly for KNN, and it saves the figures of the report in `reports/figures/`.

## Layout

- `data/`: raw dataset (not versioned), processed file of Deliverable 2, and documentation
- `notebooks/final_project.ipynb`: the final project
- `notebooks/dNN_<topic>.ipynb`: the weekly deliverables (D2 to D6)
- `reports/`: final report (Markdown and PDF) and its figures

To build the PDF from the Markdown source (needs `pandoc` and `typst`):

```bash
cd reports
pandoc final_report.md -s -o final_report.typ -V papersize=a4 -V margin.x=2cm -V margin.y=2cm
typst compile final_report.typ final_report.pdf
rm final_report.typ
```

## Development

Run notebooks top to bottom (Restart & Run All) before committing. Never commit the raw data file and never edit `data/raw/`.

## Data

City of Montreal public trees inventory, snapshot of 2026-10-07, licence CC BY 4.0. Source: https://donnees.montreal.ca/dataset/arbres. Copy used: https://doi.org/10.5281/zenodo.23540888
