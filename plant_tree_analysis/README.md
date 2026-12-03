# Plant and Tree Diversity and Palatability Analysis

Analysis of plant and tree diversity and palatability in Matobo District, Zimbabwe, using R.

## Project structure

```text
plant_tree_pasture_analysis/
├── plant_tree_analysis.Rproj
├── R/
├── scripts/
├── data/
│   ├── raw/
│   ├── interim/
│   └── processed/
├── reports/
├── notebooks/
├── docs/
├── references/
├── renv.lock
├── renv/
└── README.md
```

## Folder descriptions

- `plant_tree_analysis.Rproj` — RStudio project settings.
- `R/` — reusable R functions and project-specific helpers.
- `scripts/` — scripts for data cleaning, analysis, modelling, and reporting.
- `data/raw/` — original, unchanged source data.
- `data/interim/` — temporary or partially transformed data.
- `data/processed/` — cleaned and analysis-ready datasets.
- `reports/` — generated reports, tables, and figures.
- `notebooks/` — interactive R Markdown or Quarto analysis notebooks.
- `docs/` — project documentation.
- `references/` — data dictionaries, field guides, protocols, and supporting literature.
- `renv/` and `renv.lock` — recorded R package dependencies for reproducible environments.

## Getting started

1. Open `plant_tree_analysis.Rproj` in RStudio or open the project folder in VS Code.
2. Restore the package environment:

```r
renv::restore()
```

3. Place original source files in `data/raw/`.
4. Run analysis scripts from `scripts/` or open a notebook from `notebooks/`.
5. Write cleaned datasets to `data/processed/` and generated outputs to `reports/`.

## Reproducibility

Keep files in `data/raw/` unchanged and document data transformations in scripts or notebooks. Before sharing changes to packages, update the R environment with:

```r
renv::snapshot()
```

## Suggested workflow

1. Import and inspect the source data.
2. Clean and standardise species, site, and palatability fields.
3. Calculate diversity, abundance, and palatability summaries.
4. Explore relationships between vegetation types, sites, seasons, and species.
5. Generate tables and visualisations for the final report.

