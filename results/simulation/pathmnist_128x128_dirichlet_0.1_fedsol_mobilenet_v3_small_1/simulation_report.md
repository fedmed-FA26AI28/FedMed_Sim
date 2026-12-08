# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-08 09:13:45  
**Run Name:** `pathmnist_128x128_dirichlet_0.1_fedsol_mobilenet_v3_small_1` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `42` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **PATHMNIST**
- **Partition = dirichlet_0.1:** **Client BTA:** **FEDSOL** = **73.69%** (R72 / R72) | **Server Global:** **FEDSOL** = **73.68%** (R72 / R72)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **pathmnist** | `mobilenet_v3_small` | 1,527,081 | 5965.2 KB | `sgd` | No | **FEDSOL** | `dirichlet_0.1` | **73.69%** | R72 / R72 | 0.7522 / 0.7512 / 0.7123 | **75.08%** | R57 / R72 | 0.6587 | **73.68%** | R72 / R72 | 0.7522 / 0.7510 / 0.7122 | 0.6590 | 8782.1s |