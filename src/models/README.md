# Models

One folder per model. `dataset.py` holds the feature encoding they share.

| Folder | Model | Status |
|---|---|---|
| `kalman/` | Kalman rating model (`model.py`) | Live: the site serves it |
| `gbt/` | Gradient-boosted trees (best of XGBoost, LightGBM, CatBoost, picked by `promote.py`) | Served until Dec 2026; still retrained weekly |

A new model gets its own folder here once it wins in `evaluation/` (`make eval`).
