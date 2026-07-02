# Network exfiltration forensics

A forensic case study over ~105M network flow records (Trend Micro CTF 2019
"Wildcard 400" challenge): from flow metadata alone — timestamp, source,
destination, port, bytes — identify the exfiltrating host, its off-hours
schedule, and the covert-channel port. All analysis in pandas.

Notebook: [network_exfiltration_forensics.ipynb](network_exfiltration_forensics.ipynb)

The ~5 GB source CSV is not redistributed and the notebook ships with its
original execution outputs. Dataset source, findings, and discussion are in
the [root README](../README.md).
