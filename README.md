# AI-Based Threat Detection for Smart IoT Devices

A machine-learning **intrusion detection system (IDS)** for IoT networks, trained on the **TON_IoT** network traffic dataset. It does two things:

1. **Binary detection**: normal vs. malicious traffic (Random Forest, XGBoost)
2. **Attack-type classification**: identifies 9 attack families plus normal traffic (Random Forest)

| Task | Best model | Accuracy | Macro F1 |
|---|---|---:|---:|
| Normal vs. attack | XGBoost | **~100%** | **0.99+** |
| 10-class attack type | Random Forest | **99%** | **0.97** |

> Course project for **EMAI-644 AI for Cyber Security**, Professional Master in Artificial Intelligence, King Abdulaziz University (Fall 2025). Written up as an IEEE-format paper.

<p align="center"><img src="images/confusion_matrix_attack_types.png" width="600"></p>

## Dataset

[TON_IoT](https://research.unsw.edu.au/projects/toniot-datasets) (UNSW Canberra): `train_test_network.csv`, **211,043 network flows × 44 features** collected by Zeek. The features cover connection stats, DNS, SSL and HTTP metadata.

Classes: `normal`, `backdoor`, `ddos`, `dos`, `injection`, `mitm`, `password`, `ransomware`, `scanning`, `xss`

<p align="center"><img src="images/class_distribution.png" width="800"></p>

## Preprocessing

- **IP addresses** → integers (`ipaddress` module)
- **Binary flags** (`dns_AA`, `ssl_resumed`, …) → 0/1
- **Numerical features** → `StandardScaler`
- **Categorical metadata** (protocol, service, conn_state, SSL cipher, HTTP method, …) → one-hot encoding, which gives **866 features**
- Dropped free-text `http_uri`; renamed columns with special characters so XGBoost accepts them
- 80/20 **stratified** train/test split (42,209 test flows)

## Results

### Binary detection (normal vs. attack)

| Model | Normal recall | Attack recall | Accuracy |
|---|---:|---:|---:|
| Random Forest (depth 5) | 0.78 | 1.00 | 95% |
| **XGBoost** (depth 2) | **0.99** | **1.00** | **~100%** |

The shallow Random Forest raised false alarms on 22% of normal traffic. XGBoost cut that to about 1%.

<p align="center"><img src="images/roc_binary.png" width="500"></p>

### Attack-type classification (Random Forest, 300 trees)

| Class | Precision | Recall | F1 |
|---|---:|---:|---:|
| backdoor / ransomware / normal | 1.00 | 1.00 | 1.00 |
| ddos / dos / password / scanning | 0.99 | 0.98–0.99 | 0.99 |
| injection / xss | 0.98 | 0.97–0.98 | 0.98 |
| **mitm** | 0.69 | 0.83 | **0.76** |

**MITM** is the weakest class because it has only ~1,000 samples, compared with 20,000 for most other classes.

<p align="center"><img src="images/feature_importance.png" width="600"></p>

The most important features are traffic volume (`src_ip_bytes`, `src_pkts`), **ports**, connection duration and TCP connection state.

## Limitations & next steps

- **Possible shortcut learning:** TON_IoT was produced in a lab testbed, so attacker IPs and ports are often fixed. The model may partly learn *who* is sending traffic rather than *how* it behaves. Removing `src_ip`/`dst_ip` (and testing on held-out hosts or time windows) would give a more realistic estimate.
- Handle the MITM imbalance with class weights or SMOTE.
- Fit the scaler on the training split only.
- Test cross-dataset generalization (e.g. on CIC-IoT2023).

## Project structure

```
iot-threat-detection/
├── notebooks/iot_threat_detection.ipynb
├── data/                  # put train_test_network.csv here (not committed)
├── images/
├── requirements.txt
└── README.md
```

## How to run

```bash
pip install -r requirements.txt
# download train_test_network.csv from the TON_IoT page into data/
jupyter notebook notebooks/iot_threat_detection.ipynb
```

## Team

- **Abdullah Alharthi**
- Salman Alshareef
- Raddah Alzahrani

## Tech stack

Python · scikit-learn · XGBoost · pandas · NumPy · Matplotlib · Seaborn
