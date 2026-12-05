# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-06 01:12:28  
**Run Name:** `organamnist_128x128_dirichlet_0.3_fedsld_mobilenet_v3_small_2` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `43` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **ORGANAMNIST**
- **Partition = dirichlet_0.3:** **Client BTA:** **FEDSLD** = **92.78%** (R57 / R63) | **Server Global:** **FEDSLD** = **92.77%** (R57 / R63)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **organamnist** | `mobilenet_v3_small` | 1,529,131 | 5973.2 KB | `sgd` | No | **FEDSLD** | `dirichlet_0.3` | **92.78%** | R57 / R63 | 0.9269 / 0.9215 / 0.9234 | **92.83%** | R57 / R63 | 0.2280 | **92.77%** | R57 / R63 | 0.9269 / 0.9215 / 0.9234 | 0.2280 | 2420.2s |