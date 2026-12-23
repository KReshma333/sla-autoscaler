# Predictive Cloud Autoscaling Using AI for SLA-Aware Workload Management

Reactive (CPU > 80%) vs proactive (LightGBM forecast + Isolation Forest anomaly gate + reactive fallback) autoscaling, simulated on the same synthetic held-out workload, with a Streamlit dashboard.
Full original documentation: `docs/README_ORIGINAL.md`, `docs/RUN_GUIDE.md`.

## Run on Windows (CMD, Python 3.10+)
```
cd sla-autoscaler
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
python tests\test_consistency.py
streamlit run app.py
```
Optional (regenerates `outputs/`, overwriting the shipped results):
```
python train.py
python run_simulation.py
```
Dashboard: http://localhost:8501

## Phase 2 status (read this first)
The LightGBM model and Streamlit were **not installable in the environment where this ZIP was built**, so `train.py`, `run_simulation.py` and the dashboard were **not run** there. The shipped `outputs/` (models, results.json, plots, timeseries) are still the **Phase 1 results**, produced by the old split and old hybrid logic. The dashboard shows a warning banner until you regenerate them:
```
python train.py
python run_simulation.py
```
This retrains with the purge-gap split and writes, in addition to the Phase 1 files, `outputs/reports/policy_comparison.json/.csv` and `outputs/plots/policy_comparison.png` (view them in the dashboard section "Policy Comparison & Ablations"). No Phase 2 experimental numbers are shipped, because none were produced with the real model.

## Changes in Phase 2
- **Pending-capacity handling** (`src/sla_engine.py`, `HybridPolicy`): forecast load is judged against active + already-requested instances; no scale-up beyond `MAX_INSTANCES`; no scale-down while a scale-up is pending; cooldowns kept. The reactive fallback is still ungated by pending capacity. `config.PENDING_AWARE_SCALING = False` restores Phase 1 logic.
- **Split leakage** (`src/preprocessing.py`): a 15-row (= forecast horizon) purge gap is removed from the end of train and validation so no target crosses a boundary. Test segment is unchanged (4305 rows). Features were already causal.
- **Policy comparison and ablations** (`src/experiments.py`): reactive baseline, predictive-only, hybrid, hybrid without anomaly gate, predictive-only without anomaly gate, hybrid with Phase 1 (non-pending-aware) logic. "Hybrid without reactive fallback" is identical to predictive-only. All use identical demand, forecasts and anomaly flags.
- **Metrics:** SLA violation count/rate, avg/p95/max latency (**simulated**), instance-minutes, cost (**illustrative**), scale-up/down ops, emergency ops (observed-CPU-triggered scale-ups), oscillations (opposite ops within 30 min), forecast errors.
- **Latency-model fix** (`expected_latency_ms`): Phase 1 latency fell back to about the base value once load reached capacity. It is now continuous and non-decreasing. It did not change the Phase 1 saved results (no minute had load >= capacity).
- Dashboard: new "Policy Comparison & Ablations" page; stale-results banner. Existing pages unchanged.
- No parameters were tuned; config values are unchanged.

## Tests
`python tests\test_consistency.py` (numpy/pandas only; uses stub forecasters, does not need LightGBM).

## Limitations
- One synthetic test trace, one seed: differences between policies may be small or not significant; ablations can show no improvement and should be read as-is.
- Latency is a queueing approximation and cost uses assumed prices; neither is real-cloud performance.
