# Phishing website classification

Supervised classification of 11,055 websites from the UCI Phishing Websites
dataset (30 categorical features from URL, page content, and domain metadata).
Compares logistic regression, a decision tree, and a random forest (0.967
accuracy / 0.971 F1), inspects feature importance, and includes a
hyperparameter experiment that made the model worse — kept as a tuning lesson.

Notebook: [phishing_detection.ipynb](phishing_detection.ipynb)

Data: `Training Dataset.arff` from the UCI archive goes under `data/`
(not versioned). Download instructions, full results, and discussion are in
the [root README](../README.md).
