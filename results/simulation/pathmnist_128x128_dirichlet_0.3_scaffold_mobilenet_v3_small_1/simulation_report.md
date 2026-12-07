# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-07 17:24:33  
**Run Name:** `pathmnist_128x128_dirichlet_0.3_scaffold_mobilenet_v3_small_1` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `42` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **PATHMNIST**
- **Partition = dirichlet_0.3:** **Client BTA:** **SCAFFOLD** = **86.75%** (R34 / R66) | **Server Global:** **SCAFFOLD** = **86.74%** (R34 / R66)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **pathmnist** | `mobilenet_v3_small` | 1,527,081 | 5965.2 KB | `sgd` | No | **SCAFFOLD** | `dirichlet_0.3` | **86.75%** | R34 / R66 | 0.8360 / 0.8191 / 0.8151 | **85.66%** | R34 / R56 | 1.0758 | **86.74%** | R34 / R66 | 0.8362 / 0.8190 / 0.8150 | 1.0759 | 5815.0s |