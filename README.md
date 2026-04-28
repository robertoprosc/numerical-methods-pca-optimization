# Numerical Methods Project: PCA and Optimization

Academic project focused on:
- data preparation on the Pima Indians Diabetes dataset
- Principal Component Analysis (PCA) for dimensionality reduction
- numerical optimization examples with SciPy benchmark functions

## Repository structure

```text
TASK PCA - MN/
|-- data/
|   `-- raw/
|       `-- diabetes.csv
|-- docs/
|   `-- original_notes.txt
|-- notebooks/
|   |-- 01_pca_task_mn.ipynb
|   |-- 02_pca_definitive.ipynb
|   |-- 03_optimization_examples.ipynb
|   `-- diabetes.xls
|-- results/
|   `-- .gitkeep
|-- .gitignore
|-- requirements.txt
`-- README.md
```

## Notebooks

1. `01_pca_task_mn.ipynb`  
Initial PCA workflow and data exploration.

2. `02_pca_definitive.ipynb`  
Refined PCA workflow with cleaner preparation and analysis.

3. `03_optimization_examples.ipynb`  
Numerical optimization test functions (Rosenbrock, Zakharov, Eggholder) with visualizations.

## Setup

### Windows (PowerShell)

```powershell
cd "C:\Users\r.proscia\VS_Projects\PROGETTI ACCADEMICI\METODI NUMERICI\TASK PCA - MN"
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### macOS / Linux

```bash
cd "/path/to/TASK PCA - MN"
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```

## Run

Launch Jupyter:

```bash
jupyter notebook
```

Open notebooks in this order:
1. `notebooks/01_pca_task_mn.ipynb`
2. `notebooks/02_pca_definitive.ipynb`
3. `notebooks/03_optimization_examples.ipynb`

## Dataset note

The source dataset is stored as `data/raw/diabetes.csv`.  
For compatibility with legacy notebook code that currently reads `diabetes.xls`, a copy is present at `notebooks/diabetes.xls`.

## Suggested next improvements

1. Convert notebook logic into reusable Python modules (`src/`) and add unit tests.
2. Export key figures into `results/figures/` and reference them in this README.
3. Add a short "Results" section with explained variance and optimization outcomes.

