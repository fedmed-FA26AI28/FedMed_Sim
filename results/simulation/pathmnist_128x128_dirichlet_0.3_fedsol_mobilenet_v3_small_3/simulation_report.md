# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-08 20:55:21  
**Run Name:** `pathmnist_128x128_dirichlet_0.3_fedsol_mobilenet_v3_small_3` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `44` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **PATHMNIST**
- **Partition = dirichlet_0.3:** **Client BTA:** **FEDSOL** = **89.96%** (R69 / R69) | **Server Global:** **FEDSOL** = **89.92%** (R69 / R69)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **pathmnist** | `mobilenet_v3_small` | 1,527,081 | 5965.2 KB | `sgd` | No | **FEDSOL** | `dirichlet_0.3` | **89.96%** | R69 / R69 | 0.8682 / 0.8658 / 0.8634 | **89.61%** | R69 / R69 | 0.3800 | **89.92%** | R69 / R69 | 0.8677 / 0.8654 / 0.8630 | 0.3803 | 8094.5s |