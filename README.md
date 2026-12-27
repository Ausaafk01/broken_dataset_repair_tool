# Broken Dataset Repair Tool

A notebook-based tabular data profiling, issue detection, and automated repair pipeline for CSV datasets. Status: `College pipeline — CLI/script, not deployed`.

## Tech Stack

- Python 3
- `pandas`, `numpy`
- `scikit-learn` (`RandomForestClassifier`, `LabelEncoder`), `joblib`
- Jupyter Notebooks (`.ipynb`), `papermill`

## Project Structure

```text
├── config/runtime_config.json   # Input dataset path configuration
├── data/                        # Raw sample CSVs, synthetic data, working, and cleaned outputs
├── images/                      # Flowchart and system architecture diagrams
├── models/                      # Trained semantic classifier (semantic_model.pkl) and training CSV
├── notebooks/                   # Pipeline stage notebooks (00–10) and _executed_* outputs
├── reports/                     # Profiling, semantic, issue, repair plan, audit, and eval reports
└── utils/                       # Empty placeholder directory
```

## How It Works

- **Ingestion & Profiling (`01_ingestion.ipynb`, `02_profiling.ipynb`)**: Loads the CSV configured in `runtime_config.json`, adds a deterministic `id` column if absent, writes `df_working.csv`, and computes column-level profile metrics (`dataset_profile.csv`/`.json`).
- **Semantic Typing (`03_semantics.ipynb`, `03b_semantics.ipynb`)**: Classifies column semantic types using rule-based heuristics and a `RandomForestClassifier` (`models/semantic_model.pkl`, trained via `09_semantic_training.ipynb`).
- **Issue Detection & Planning (`04_issue_detection.ipynb`, `05_repair_planner.ipynb`)**: Flags column issues (missing values, high cardinality, identifiers) and generates a prioritized `repair_plan.csv`.
- **Repair, Audit & Evaluation (`06_auto_repair.ipynb`–`08_quality_evaluation.ipynb`)**: Executes planned repairs (such as missing-value imputation) into `data/cleaned/df_cleaned.csv`, logs changes in `audit_log.csv`, and writes `evaluation_report.csv`.
- **Orchestration (`10_automation.ipynb`)**: Runs stages `01` through `08` sequentially via `papermill` with fail-fast execution and logs results to `pipeline_execution_log.json`.

## Setup & Run

No `requirements.txt` or package manifest exists in the repository. Install the imported packages and execute the automation notebook from the repo root:

```bash
pip install pandas numpy scikit-learn joblib papermill jupyter
jupyter nbconvert --to notebook --execute notebooks/10_automation.ipynb
```

`notebooks/10_automation.ipynb` validates `data/input/new_dataset.csv` and writes `notebooks/config/runtime_config.json` before invoking `papermill` on each stage notebook.

## Limitations / Next Steps

- Notebooks `04`, `06`, `07`, and `08` hardcode `PROJECT_ROOT = "/media/ausaafkhan/New Volume1/project_exhibition/broken_dataset_repair"`, causing path failures on other machines.
- `10_automation.ipynb` expects `data/input/new_dataset.csv`, which is not present in `data/`.
- `06_auto_repair.ipynb` only modifies data for `impute_missing`; `evaluate_high_cardinality` and `mark_as_identifier` are no-ops, and there is no `requirements.txt` or test suite.
