# Customer Churn Prediction

**Type:** Educational portfolio prototype | **Business owner:** Customer success / subscription business

**Independent AI-assisted portfolio prototype.** Uses fictional or synthetic data; not a deployed commercial system or a claim of prior client work.

## Business problem

Find which subscriptions may benefit from proactive support before cancellation.

## Data and scope

4,200 fictional subscription records, no personal identifiers; features such as tenure, support tickets and usage change.

## Architecture and implementation

Standardized logistic regression; stratified train/validation/test; validate threshold for recall and review capacity.

```
Customer features → Train / validation / test → Logistic Regression → Calibrated threshold → Retention review
```

Source: [churn_prediction.py](churn_prediction.py)

## Run

From this repository root (Python 3.10+):

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Run and test:

```bash
python run.py
python -m unittest -v
```

## Evaluation

ROC AUC 0.756; recall 69.1%; precision 32.4% on 840 test records. Ranking is imperfect.

These results reflect simulated inputs only, not a production benchmark.

## Decision support and limitations

Customer-success team reviews risk patterns; no automatic exclusion, penalties or eligibility decisions.

## Path to production

Test on actual opt-in customer records, temporal splits, calibration, explainability, randomized retention experiments and privacy checks.

## Business impact and success measures

Track retention uplift, campaign cost and customer experience through controlled experiments.

These are proposed business KPIs, not measured commercial outcomes.

## Evaluation artifact

See [sample-results.json](sample-results.json) for the actual offline demo output. Metrics reflect the generated data only.

## Optional interactive demo

```bash
pip install -r requirements-ui.txt
streamlit run app.py
```

The Streamlit interface is provided for local use and was not runtime-tested.

## Files

- `churn_prediction.py`: model or workflow and synthetic fixtures
- `common.py`: shared helper functions
- `run.py`: standalone command-line demo
- `test_project.py`: automated validation
- `app.py`: optional Streamlit interface
- `sample-results.json`: reproducible offline evaluation
