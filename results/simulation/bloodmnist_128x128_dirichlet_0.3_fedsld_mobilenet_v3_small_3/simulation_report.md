# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-06 11:06:51  
**Run Name:** `bloodmnist_128x128_dirichlet_0.3_fedsld_mobilenet_v3_small_3` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `44` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **BLOODMNIST**
- **Partition = dirichlet_0.3:** **Client BTA:** **FEDSLD** = **92.34%** (R62 / R62) | **Server Global:** **FEDSLD** = **92.37%** (R62 / R62)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **bloodmnist** | `mobilenet_v3_small` | 1,526,056 | 5961.2 KB | `sgd` | No | **FEDSLD** | `dirichlet_0.3` | **92.34%** | R62 / R62 | 0.9239 / 0.9192 / 0.9184 | **92.44%** | R62 / R62 | 0.2658 | **92.37%** | R62 / R62 | 0.9238 / 0.9195 / 0.9186 | 0.2656 | 876.0s |