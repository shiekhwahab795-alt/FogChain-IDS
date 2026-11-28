[README_FogChain.md](https://github.com/user-attachments/files/35547995/README_FogChain.md)
# FogChain-IDS

**FogChain-IDS: Scalable and Privacy-Preserving Federated Intrusion Detection With Accountable Robust Aggregation Under Secure Aggregation**

Official code for the paper submitted to *IEEE Transactions on Information Forensics and Security (TIFS)*.

> Sheikh Abdul Wahab†, Ayesha Saadia\*, Noshina Tariq†, Muhammad Rizwan Rashid Rana†
> † Equal contribution · \* Corresponding author: ayeshasaadia23@gmail.com
> Air University · FAST-NUCES · SZABIST University, Islamabad, Pakistan

---

## Overview

FogChain-IDS is a **client → fog → cloud** federated intrusion-detection framework. It detects poisoning **while client updates stay hidden under secure aggregation**, records evidence on a permissioned blockchain, and uses that ledger to **find attackers after the fact and recover the model**.

### One FogChain round

1. Sampled clients train locally (FedProx), **clip** their update and optionally add **distributed DP noise**.
2. Each client commits to its update with a signed `SHA-256` commitment, which its fog writes to the **fog chain**.
3. **Commit-then-reveal sketching:** the random sketch matrix *P* is derived from the hash of the commitment block, and clients send the sketch *s = P·u*.
4. **Sketch audit** (the same at every fog, recorded on the ledger):
   - cohort-relative **root trust**, scored against a root update computed on a small clean set
   - noise-aware **norm bound**
   - **sketch consistency** check (catches clients that lie about their sketch)
   - **CUSUM** sequential attribution across rounds
5. Fogs aggregate under **secure aggregation**; the cloud aggregates the fog sums with FedAvgM and finalises blocks with **PBFT** among fogs.

### Security building blocks (pure NumPy + `cryptography`, unit-tested)

- **Secure aggregation:** Bonawitz-style double masking over Z₂⁶⁴, with X25519 pairwise masks, private self-masks, and Shamir t-of-g shares, so a fog can handle clients that drop out or are rejected without ever seeing an individual update.
- **Client-level differential privacy:** clipping plus distributed Gaussian noise, tracked with an RDP accountant (subsampled Gaussian).
- **Permissioned blockchain:** one hash-chained, Merkle-rooted ledger per fog plus a cloud chain, Ed25519 signatures and PBFT finality.

### Models

- **FTT-lite** (federated backbone): a small FT-Transformer with about 110k parameters, small enough to run on a gateway.
- **Hybrid CNN-BiLSTM-Attention** from our earlier ITC paper, kept as a centralized reference.
- Centralized baselines: LR, RF, XGBoost, LightGBM, and an FTT + XGB + LGBM soft-voting ensemble tuned on validation only.

## Key Results

Poisoning, attribution and recovery results use 100 clients and 3 seeds on CICIoT2023 and TON_IoT.

| Finding | Result |
|---|---|
| Poisoning robustness | **Best average rank** among 8 aggregation rules under 6 attacks (2.00 on CICIoT2023, 2.06 on TON_IoT; Friedman p < 10⁻⁸) |
| Backdoor attack success rate | **2.2% / 2.6%** (CICIoT2023 / TON_IoT) vs **68% / 96%** with a norm bound |
| Honest updates discarded | 2.6% – 4.1% |
| Attacker attribution (CUSUM on the ledger) | mean F1 **0.98** |
| Rollback + replay | about **18%** of retraining cost, matches an oracle (backdoor ASR 85.3% → 3.5%) |
| Clean federation, 100 clients (macro-F1) | CICIoT2023 **0.838** vs FedAvg 0.816 · TON_IoT 0.914 vs 0.916 · UNSW-NB15 0.439 vs 0.416 |
| 30% client drop-out during SecAgg | macro-F1 0.801 ± 0.005, within seed variance |
| Membership inference (LiRA) | AUC **0.496**, no measurable leakage |
| Client-level DP (1000 clients) | macro-F1 0.663 at ε = 13.8 · 0.603 at ε = 5.7 (δ = 10⁻⁵) |
| Zero-day (k-NN on embeddings) | AUROC 0.856 (unseen web attacks) · 0.923 (unseen spoofing) |
| Overhead | 10–15% slower than FedAvg end to end · 855 kB upload per client · model 0.44 MB (0.15 MB int8), < 2 ms per flow on one CPU thread |

**Limitations:** the audit-aware **adaptive attacker is not detected**, but it lowers macro-F1 by at most 3.2 points. Locally noised sketches still leak (per-sketch ε > 50). Replay is unreliable when attribution is weak (TON_IoT forensic mode).

## Datasets

All datasets are downloaded automatically from Kaggle (`kagglehub`). Preprocessing is **leakage-controlled**: duplicates and label conflicts are removed before splitting, and every transform is fitted on training data only.

| Name | Description |
|---|---|
| **CICIoT2023** | All CSV files streamed: per-family sample (≤200k rows) plus a 1% natural-distribution pool, 7 families, capped at 60k rows per class |
| **TON_IoT** | Network train-test file. IPs, ports, timestamps and free-text fields removed; stratified split |
| **TON_IoT-T** | Same data with a class-wise **temporal** split (earliest 70% / next 15% / latest 15%), used as a drift test |
| **UNSW-NB15** | Official train/test partition (test rows also seen in training are removed) |

## Experiments

| Part | Content |
|---|---|
| **0b** | Smoke test (2–4 min): every defense, attack, DP mode and forensic path on synthetic data |
| **A** | Centralized baselines, every dataset × seed (balanced test; natural test as well for CICIoT2023) |
| **B** | Scalability: **20 / 100 / 400 / 1000 clients** (4–20 fogs) with SecAgg + sketch audit + ledger + PBFT, compared with flat FedAvg; client drop-out study |
| **C** | Poisoning: 10 attacks × 11 defenses, plus ablations and a non-IID severity study (α ∈ {0.1, 0.5, 1.0}) |
| **D** | Ledger forensics: CUSUM attribution, change-point estimate, recovery (Revert / Heal / FedRecover / rollback-replay) |
| **E** | Evasion: L∞-PGD, **problem-space PGD**, CW + restarts, AutoAttack, transfer to tree ensembles, surrogate-adaptive attack; federated adversarial training |
| **F** | Privacy: client-level DP (σ ∈ {0, 0.8, 1.0, 1.5}, 1000 clients), audit-vs-privacy trade-off (sketch noise), **LiRA** membership inference, gradient inversion |
| **G** | Zero-day detection (leave-one-family-out): MSP, energy, Mahalanobis, k-NN |
| **H** | Resources: communication, PBFT latency, SecAgg cost, hierarchical vs flat ledger, edge cost (int8, CPU latency, ONNX / TorchScript, Raspberry Pi script) |
| **I** | Propositions (tamper evidence, sketch consistency, …) and their numerical checks |

**Attacks:** label flip, sign flip (−5×), scaling (10×), Gaussian, ALIE, Min-Max, IPM, backdoor, **adaptive** (audit-aware), **sketch-lie**, nullspace.

**Defenses in the notebook:** FedAvg, Median, Trimmed Mean, Multi-Krum, FLTrust, FLAME, DnC, FreqFed, FLDetector-lite, NormBound and **FogChain (ours)**. The paper reports eight of them: FedAvg, Median, FLTrust, FLAME, DnC, FreqFed, NormBound (RoFL-style) and FogChain-IDS.
FogChain only sees sketches, commitments and fog sums. Most baselines are *given* plaintext updates, a setting that favours them over FogChain.

## Repository Structure

```
├── FogChain_IDS_SmartCity_v4.2_final_tables.ipynb   # Full pipeline (Parts 0–I + summary tables)
└── README.md
```

## Quick Start (Google Colab)

1. Open the notebook in Colab with a GPU (T4 or better).
2. Edit the **CONFIG** cell:
   - `PROFILE`: `'quick'` | `'medium'` (paper results) | `'paper'` | `'full'`
   - `BACKBONE`: `'ftt'` (default) or `'hybrid'`
   - `SMOKE_TEST = True` runs the 2–4 min end-to-end check first (recommended)
3. `Runtime → Run all` and allow Google Drive access.

Everything is saved to `MyDrive/FogChain_IDS/`. With `RESUME = True`, finished runs are cached, so an interrupted session continues where it stopped.
*Optional:* if `MyDrive/CMES_IoT_IDS_v3_full` exists, the CICIoT2023 sample from our ITC paper is reused.

## Key Settings

| Setting | Value |
|---|---|
| Clients / fogs | 20/4 · 100/5 · 400/10 · 1000/20 |
| Rounds | 100 – 200 |
| Client fraction per round | 0.10 (10–100 clients) |
| Dirichlet α | 0.5 |
| FedProx μ / server momentum | 0.01 / 0.5 |
| Sketch dimension *k* | 256 |
| CUSUM drift / threshold | 2.5 / 8.0 |
| Poisoning | 40 rounds, attack starts at round 10 |
| DP δ | 1e-5 |

## Outputs

- `FogChain_IDS/results/`: all result tables (CSV) and the paper summary tables
- `FogChain_IDS/figures/`: all figures
- `FogChain_IDS/models/`: trained models; ONNX / TorchScript exports and the Raspberry Pi benchmark script

## Requirements

Python 3.10+, PyTorch, scikit-learn (≥1.3, for HDBSCAN), XGBoost, LightGBM, cryptography, scipy, pandas, numpy, matplotlib, pyarrow, onnx, onnxscript, kagglehub. Missing packages are installed automatically.

## Changelog

- **v4.2 (2026-11-27):** table fixes only (ablation table restricted to CICIoT2023, attribution-vs-scale table restricted to 20% attackers, LiRA without DP); no experiment re-run.
- **v4.1 (2026-11-26):** noise-aware norm bound for noisy sketches; fixes to DP training (server step, constant client LR); Parts D and F recomputed.
- **v4:** new audit (cohort-relative root trust, sketch-verified norm bound, CUSUM), new DP mode and poisoning protocol.

## Citation

```bibtex
@article{wahab2026fogchain,
  title   = {FogChain-IDS: Scalable and Privacy-Preserving Federated Intrusion Detection
             With Accountable Robust Aggregation Under Secure Aggregation},
  author  = {Wahab, Sheikh Abdul and Saadia, Ayesha and Tariq, Noshina and Rana, Muhammad Rizwan Rashid},
  journal = {IEEE Transactions on Information Forensics and Security},
  year    = {2026},
  note    = {Under review}
}
```

## Contact

Ayesha Saadia: ayeshasaadia23@gmail.com
