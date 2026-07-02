# Network Security ML

English | [Português (BR)](README.pt-BR.md)

Three case studies in detecting network threats with machine learning, each
matching a different data reality of security work: **unsupervised intrusion
detection** when attack labels do not exist, **supervised phishing
classification** when they do, and **large-scale flow forensics** when the
question is not "train a model" but "find the attacker in 105.7 million rows".
Every number below comes from executed notebook cells committed in this
repository.

## Results at a glance

| Study | Data | Method | Headline result |
|---|---|---|---|
| [01 — Intrusion detection](01-intrusion-detection/) | CICIDS2017, 2.83M flows | Isolation Forest trained on benign traffic only | Precision 0.79 at 2.6% FPR after threshold tuning |
| [02 — Phishing detection](02-phishing-detection/) | UCI Phishing Websites, 11,055 sites | Logistic regression vs. decision tree vs. random forest | RF: 0.967 accuracy, 0.971 F1 |
| [03 — Network forensics](03-network-forensics/) | 105.7M flow records | Hypothesis-driven pandas aggregation | Exfiltrating host and covert-channel port identified |

## 01 — Unsupervised intrusion detection

**Problem.** Detect attacks in network traffic without training on attack
labels — the realistic production setting, where labeled attacks only exist
after the fact.

**Data.** [CICIDS2017](https://www.unb.ca/cic/datasets/ids-2017.html)
(Canadian Institute for Cybersecurity, UNB): 2,830,743 flows over five capture
days, 19.7% attacks across 14 classes (DoS/DDoS, port scan, brute force, web
attacks, infiltration, botnet), with 78 flow-level features.

**Method.** Isolation Forest fit exclusively on benign training flows, turning
it into a novelty detector. The default decision threshold yields F1 0.474 at
an unusable 11.9% false-positive rate, so the operating point is moved by
thresholding the anomaly score at its 10th percentile.

**Results.** Threshold tuning raises precision from 0.49 to **0.79** and cuts
FPR from 11.9% to **2.6%** (recall 0.40, F1 0.535) — the right trade for an
alert queue triaged by humans. The per-class breakdown is the real finding:

- Detected well: Heartbleed (100%), Infiltration (91.7%), volumetric DoS/DDoS
  (33–64%) — attacks that distort individual flow statistics.
- Nearly invisible: PortScan (0.1%), SSH-Patator (0.1%), FTP-Patator and web
  attacks (0%) — attacks whose flows are individually normal. A scan probe or
  a failed login only looks anomalous in aggregate, across flows, which a
  per-flow model cannot represent.

That boundary — flow-distorting attacks vs. attacks with benign-looking
per-flow signatures — is the honest limit of per-flow anomaly detection, and
it motivates aggregating per source host over time windows as the next step.

## 02 — Phishing website classification

**Problem.** Classify websites as phishing or legitimate from features
extractable without visiting judgment: URL shape, certificate state, anchor
behavior, domain metadata.

**Data.** [UCI Phishing Websites](https://archive.ics.uci.edu/dataset/327/phishing+websites)
(Mohammad, McCluskey & Thabtah): 11,055 sites, 30 categorical features encoded
as -1/0/1, near-balanced classes.

**Method.** Three models along the capacity axis — logistic regression,
decision tree, random forest — with a fixed train/test split and seeds for
reproducibility, plus a feature-importance read and a depth-capping
experiment.

**Results.**

| Model | Accuracy | F1 |
|---|---|---|
| Logistic regression | 0.9245 | 0.9339 |
| Decision tree | 0.9575 | 0.9625 |
| Random forest | **0.9670** | **0.9712** |
| RF, 200 trees, max_depth=10 | 0.9507 | 0.9573 |

The 3–4 point gap between the linear model and the trees quantifies how much
of the phishing signal lives in feature interactions. Two features dominate
importance (SSL state 0.33, anchor URLs 0.25), matching analyst intuition.
The last row is a deliberate honest result: capping tree depth — a common
regularization reflex — made the forest worse, because bagging already
controls variance and the cap removed capacity the problem was using.
Hyperparameter changes are experiments, not upgrades.

## 03 — Network exfiltration forensics

**Problem.** Given only flow metadata (timestamp, src, dst, port, bytes) for
an enterprise network under attack, identify who is exfiltrating data and
through what channel.

**Data.** 105.7M flow records from the Trend Micro CTF 2019 "Wildcard 400"
network analysis challenge (mirrored in [this Kaggle notebook](https://www.kaggle.com/code/hawkcurry/data-analysis-for-network-security-101-questions)).
The ~5 GB CSV is not redistributed; the notebook preserves its original
execution outputs. Analysis is plain pandas — at this size the dataset still
fits in memory on a large machine, and every question reduces to a group-by.

**Method and findings.** Hypothesis-driven aggregation: classify traffic
direction from IP ranges, then test one attacker behavior per question.

- Baseline: 2.36 TB total — inbound 55.5%, outbound 29.9%, internal 14.6%.
- Volume concentration: host `13.37.84.125` sent **10.6 GB** outbound, far
  above any peer — consistent with systematic exfiltration.
- Time-of-day split: the same host moves **7.9 GB** outside business hours
  (09:00–17:00), pointing to a scheduled, automated transfer.
- Port concentration: ranking ports by their largest single sender exposes
  **port 36** (no standard service) carrying a ~2 GB one-way transfer — a
  covert-channel profile analogous to DNS exfiltration.

No payload inspection, no signatures: direction classification, group-bys,
and one concentration metric isolate the actor.

## How to run

```bash
git clone https://github.com/daniel-lacerda/network-security-ml
cd network-security-ml
python -m venv .venv && source .venv/bin/activate   # or: uv venv .venv
pip install -r requirements.txt                     # or: uv pip install -r requirements.txt
```

Datasets are not versioned (see `.gitignore`); each notebook expects its data
under the project's `data/` directory:

- **01** — CICIDS2017 "MachineLearningCSV": request via the
  [CIC dataset page](https://www.unb.ca/cic/datasets/ids-2017.html) (downloads
  are gated behind a form; community mirrors of the eight `MachineLearningCVE`
  CSVs exist, e.g. [on Hugging Face](https://huggingface.co/datasets/c01dsnap/CIC-IDS2017)).
  Place the CSVs in `01-intrusion-detection/data/MachineLearningCVE/`.
- **02** — [UCI Phishing Websites zip](https://archive.ics.uci.edu/static/public/327/phishing+websites.zip):
  extract `Training Dataset.arff` into `02-phishing-detection/data/`.
- **03** — not re-runnable without the ~5 GB CTF CSV; the notebook ships with
  its outputs and is meant to be read.

Then run the notebooks top to bottom (`jupyter lab` or
`jupyter nbconvert --to notebook --execute`). Notebook 01 needs roughly 8 GB
of RAM and a few minutes for the forest.

## Data sources and licenses

- **CICIDS2017** — Canadian Institute for Cybersecurity, University of New
  Brunswick. Sharafaldin, Lashkari & Ghorbani, *Toward Generating a New
  Intrusion Detection Dataset and Intrusion Traffic Characterization*,
  ICISSP 2018. [Dataset page](https://www.unb.ca/cic/datasets/ids-2017.html).
- **Phishing Websites** — Mohammad, R. & McCluskey, L., UCI Machine Learning
  Repository, [doi:10.24432/C51W2X](https://doi.org/10.24432/C51W2X).
- **Flow forensics dataset** — Trend Micro CTF 2019, "Wildcard 400" challenge;
  available via [Kaggle](https://www.kaggle.com/code/hawkcurry/data-analysis-for-network-security-101-questions).

All datasets belong to their respective owners and are not redistributed here.

Developed as part of the Data Science postgraduate program at UFMG (Federal
University of Minas Gerais).

## License

Code and text are MIT-licensed — see [LICENSE](LICENSE).
