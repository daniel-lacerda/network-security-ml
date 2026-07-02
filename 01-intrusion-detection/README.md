# Unsupervised intrusion detection

Isolation Forest trained on benign traffic only, evaluated against 2.83M
labeled flows from CICIDS2017. Tuning the anomaly-score threshold trades
recall for precision (0.79 precision at 2.6% FPR), and a per-attack-class
breakdown shows which attack families per-flow anomaly detection can see and
which it is structurally blind to.

Notebook: [intrusion_detection_isolation_forest.ipynb](intrusion_detection_isolation_forest.ipynb)

Data: the CICIDS2017 `MachineLearningCVE` CSVs go under `data/MachineLearningCVE/`
(not versioned). Download instructions, full results, and discussion are in the
[root README](../README.md).
