# Reading the time-based model split

The training code separates observations by time and uses time-series cross-validation on the training window for candidate comparison. Start with one prediction target and locate the corresponding feature list, split boundaries, and model results. Keep these with any claim about performance.

The FastAPI backend exposes model and validation information from the prepared artifacts. A model-serving smoke check exercises those artifacts, while the ML tests check feature assembly and leakage assumptions. SHAP values describe how a model attributes its prediction to inputs.

## Source files

- [Chronological training and evaluation](../ml/src/uhei/train.py)
- [Feature engineering](../ml/src/uhei/features.py)
- [Model and validation routes](../backend/app/api/routes.py)
- [Model card](../docs/model-card.md)
