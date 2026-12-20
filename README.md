# Argentina Real Wages vs. Inflation (EDA)

Exploratory data analysis of real wages vs. inflation in Argentina using official monthly series, focusing on sectoral heterogeneity and methodological differences before any visualization or modeling.

## Data Sources (downloaded 2026-12-20)
- **IPC Nivel General (INDEC / datos.gob.ar):** monthly consumer price index (`data/raw/`).
- **Índice de Salarios (INDEC / datos.gob.ar):** monthly wage index (`data/raw/`).
- **RIPTE:** average taxable remuneration of stable workers (`data/raw/`).

## Repository Structure
- `data/raw/`: raw CSV files as downloaded (with `.gitkeep`).
- `data/processed/`: aligned and deflated tables (with `.gitkeep`).
- `notebooks/`: Colab/Jupyter notebooks (`01_ingesta_y_alineacion.ipynb`).
- `reports/figures/`: exported Matplotlib/Seaborn charts for LinkedIn.

## Methodological Notes
- Deflating compares index levels on a common base rather than subtracting percentage changes.
- Wage series differ in coverage, lag, and composition (e.g., informal sector reporting lags and RIPTE tenure/cap rules).
