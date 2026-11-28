# Running KDD_Checkpoint3.ipynb and KDD_Checkpoint4.ipynb

Tested with Python 3.12 on Linux. Any Python 3.11 or newer should work.

## 1. Files needed

Put these in one folder (for example,'nyc-airbnb-prediction'):

- `KDD_Checkpoint3.ipynb`
- `listings.csv.gz` (Inside Airbnb NYC listings, June 2026)
- `requirements.txt`

The notebook reads `listings.csv.gz` from its own folder, so start Jupyter from that folder.

The notebook also loads `outputs/results.json` from Checkpoint 2. If that file is missing, copy the `outputs` folder from the Checkpoint 2 work into this folder. The notebook creates `outputs/` and `figures/` itself if they are missing.

## 2. Create the environment

With uv:

```bash
cd project_nyc
uv venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
uv pip install -r requirements.txt
```

With plain pip:

```bash
cd project_nyc
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

## 3. Run the notebook

Interactive:

```bash
jupyter notebook KDD_Checkpoint3.ipynb
```

Run all cells from the top (Kernel > Restart & Run All).

Without opening a browser:

```bash
jupyter nbconvert --to notebook --execute --inplace KDD_Checkpoint3.ipynb \
    --ExecutePreprocessor.timeout=7200
```

## 4. What to expect

- Run time is about 8 to 10 minutes on 16 cores. The tuning and cross-validation steps use `joblib` and run in parallel, so fewer cores will take longer.
- Figures appear inside the notebook. Copies are saved to `figures/` (`cp3_fig1` to `cp3_fig6`).
- Result tables are saved to `outputs/` (`cp3_table*.csv`, `cp3_folds_*.csv`, `results_cp3.json`).
- The random seeds are fixed (42, 43 and 101 to 103), so results should match the report. Small differences are possible with other library versions.
- The test set is split off at the start but is not evaluated. It is used only in Checkpoint 4.

## Troubleshooting

- `FileNotFoundError: listings.csv.gz`: Jupyter was started from a different folder. Start it from `project_nyc`.
- `FileNotFoundError: outputs/results.json`: copy the Checkpoint 2 `outputs` folder here.
- The notebook is slow: the parallel steps are set to use up to 15 workers, so a machine with fewer cores will take longer.

---

# Running KDD_Checkpoint4.ipynb

Same environment as above. Extra requirements: `outputs/results_cp3.json` (written by the Checkpoint 3 notebook) must be present, because Checkpoint 4 reads the tuned settings from it and checks that the row count matches.

```bash
jupyter nbconvert --to notebook --execute --inplace KDD_Checkpoint4.ipynb \
    --ExecutePreprocessor.timeout=7200
```

- Run time is about 10 to 15 minutes on 16 cores.
- This notebook scores the held-out test set once (Section 7.2). Run it from the top rather than re-running single cells.
- Figures are saved to `figures/` (`cp4_fig1` to `cp4_fig6`), tables and `results_cp4.json` to `outputs/`.
