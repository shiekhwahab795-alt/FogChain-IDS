# FogChain-IDS

**Scalable and Privacy-Preserving Federated Intrusion Detection With Accountable Robust Aggregation Under Secure Aggregation**

Sheikh Abdul Wahab, Ayesha Saadia, Noshina Tariq, Muhammad Rizwan Rashid Rana
*Manuscript submitted to IEEE Transactions on Information Forensics and Security.*

FogChain-IDS is a client–fog–cloud federated intrusion-detection framework for smart-city IoT. Client updates stay hidden by secure aggregation, yet every fog can still audit them, the federation can name the clients that poisoned it, and a poisoned model can be repaired without plaintext history:

- **Commit-then-reveal sketches.** Each client commits to its clipped update on its fog's ledger; only then is a random projection derived from the hash of that ledger block, and the client sends a 256-dimensional sketch of its update.
- **Sketch audit under secure aggregation.** The fog checks cohort-relative root trust, a sketch-verified norm bound and the consistency between the sketches and the securely aggregated sum (with group testing to isolate clients that lie about their sketch).
- **Accountability.** Per-round audit evidence is written to hash-chained fog ledgers anchored in a PBFT-agreed cloud chain; a CUSUM test accuses persistent attackers and estimates the onset of the attack, and anyone holding the ledger can recompute both.
- **Recovery.** Revert to the ledger change point, or roll back and replay the logged schedule without the accused clients.

## Repository contents

| Path | Content |
|---|---|
| `notebooks/FogChain_IDS.ipynb` | Complete pipeline: data preparation, all experiments, tables and figures of the paper |
| `results/SHARE_ALL_medium.txt` | Summary tables of the run reported in the paper (`PROFILE='medium'`, seeds 42–44) |
| `docs/FogChain-IDS_Supplementary.pdf` | Supplementary material: architecture, training, data splits and environment (T-IFS deep-learning checklist) |
| `requirements.txt` | Exact package versions of the run reported in the paper |

## Datasets

All datasets are public and are downloaded by the notebook through `kagglehub`:

| Dataset | Source | Use in the paper |
|---|---|---|
| CICIoT2023 | Canadian Institute for Cybersecurity, University of New Brunswick | main dataset (7 families) |
| TON_IoT (network) | UNSW Canberra | second poisoning/recovery dataset (10 classes) |
| UNSW-NB15 | UNSW Canberra | official split (10 classes) |

The notebook removes duplicates and conflicting labels before splitting, fits every transform on the training split only, and keeps the splits fixed across seeds (see Section VI-A of the paper and Section III of the supplementary material).

## How to reproduce

The code was developed and run on **Google Colab with one NVIDIA T4 GPU** (Python 3.13.18, PyTorch 2.14.1, scikit-learn 1.6.1, XGBoost 3.4.1, LightGBM 4.6.0).

1. Open `notebooks/FogChain_IDS.ipynb` in Colab and select a GPU runtime.
2. Add a Kaggle API key as Colab *Secrets* (`KAGGLE_USERNAME`, `KAGGLE_KEY`) or upload `kaggle.json` to `MyDrive/`.
3. In the configuration cell choose a profile:

   | `PROFILE` | What it runs | T4 time |
   |---|---|---|
   | `'quick'` | whole pipeline, CICIoT2023 only, one seed | ≈ 8–10 h |
   | `'medium'` | **results of the paper**: 3 datasets, 3 seeds | ≈ 30–40 h (≈ 12–15 h on A100/L4) |
   | `'paper'`, `'full'` | larger grids (4 datasets, more rounds and clients) | 60 h + |

4. *Runtime → Run all*. Results, models and checkpoints are cached in `MyDrive/FogChain_IDS/`; if Colab disconnects, run all cells again and the notebook resumes where it stopped.
5. Each part writes its tables to `MyDrive/FogChain_IDS/results/` (CSV), its figures to `figures/` and a text summary to `share/SHARE_<part>.txt`. `share/SHARE_ALL.txt` contains all summary tables; compare it with `results/SHARE_ALL_medium.txt` in this repository.

`SMOKE_TEST = True` (default) first runs a 3–5 minute synthetic end-to-end test of every code path; set it to `False` once it has passed.

### Main settings

| Setting | Value |
|---|---|
| Backbone | FT-Transformer (3 blocks, d = 64, 4 heads, 106,695 parameters) |
| Federation | Dirichlet α = 0.5; 20 / 100 / 400 clients with 4 / 5 / 10 fogs; 10% of clients per round |
| Local training | AdamW, cosine LR from 2e-3, 2 local epochs (20–60 steps), FedProx μ = 0.01, server momentum 0.5 |
| Audit | sketch k = 256, κ = 3, norm slack 1.25, CUSUM δ = 2.5, h = 8 |
| Poisoning | 20% malicious clients from round 10 of 30; seeds 42, 43, 44 |
| Secure aggregation | X25519 key agreement, Shamir sharing, masks over Z_2^64, Ed25519 signatures |

The complete list of hyperparameters is in the supplementary material.

## Code and data availability

All code needed to reproduce the reported results is in this repository; the datasets are available from their original providers.

## Citation

If you use this code, please cite the paper (the reference will be updated after publication):

```bibtex
@article{wahab2026fogchainids,
  author  = {Wahab, Sheikh Abdul and Saadia, Ayesha and Tariq, Noshina and Rana, Muhammad Rizwan Rashid},
  title   = {{FogChain-IDS}: Scalable and Privacy-Preserving Federated Intrusion Detection With Accountable Robust Aggregation Under Secure Aggregation},
  journal = {IEEE Transactions on Information Forensics and Security},
  year    = {2026},
  note    = {Under review}
}
```

## Contact

Ayesha Saadia (corresponding author), Faculty of Computing and Artificial Intelligence, Air University, Islamabad, Pakistan — ayeshasaadia23@gmail.com

## License

Released under the MIT License (see `LICENSE`).
