# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-08 16:20:59  
**Run Name:** `pathmnist_128x128_dirichlet_0.3_fedsol_mobilenet_v3_small_1` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `42` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **PATHMNIST**
- **Partition = dirichlet_0.3:** **Client BTA:** **FEDSOL** = **88.23%** (R64 / R78) | **Server Global:** **FEDSOL** = **88.25%** (R64 / R78)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **pathmnist** | `mobilenet_v3_small` | 1,527,081 | 5965.2 KB | `sgd` | No | **FEDSOL** | `dirichlet_0.3` | **88.23%** | R64 / R78 | 0.8501 / 0.8414 / 0.8283 | **87.56%** | R64 / R78 | 0.3948 | **88.25%** | R64 / R78 | 0.8505 / 0.8416 / 0.8285 | 0.3948 | 7993.7s |