# ML-DDoS-Detection-Using-CIC-DDoS-2019
Incremental DDoS detection pipeline — chunked training &amp; inference on CIC-DDoS2019 (XGBoost, LightGBM, MLP, GNB)


## Key highlights
- Incremental (chunked) training on Day1 (~8.3M rows) with checkpointing.
- Chunked evaluation & inference on Day2 (~1.86M rows); outputs metadata + `predicted_label`.
- Models: XGBoost (warm-start), LightGBM (init_model), scikit-learn MLP & GaussianNB (partial_fit).
- Preprocessing: CICFlowMeter → cleaning → SMOTE (optional) → PCA → PC1..PC6.
