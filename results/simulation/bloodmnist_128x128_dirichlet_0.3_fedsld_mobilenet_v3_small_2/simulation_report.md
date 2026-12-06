# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-06 10:51:56  
**Run Name:** `bloodmnist_128x128_dirichlet_0.3_fedsld_mobilenet_v3_small_2` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `43` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **BLOODMNIST**
- **Partition = dirichlet_0.3:** **Client BTA:** **FEDSLD** = **93.72%** (R50 / R63) | **Server Global:** **FEDSLD** = **93.72%** (R50 / R63)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **bloodmnist** | `mobilenet_v3_small` | 1,526,056 | 5961.2 KB | `sgd` | No | **FEDSLD** | `dirichlet_0.3` | **93.72%** | R50 / R63 | 0.9349 / 0.9296 / 0.9297 | **94.54%** | R50 / R63 | 0.1970 | **93.72%** | R50 / R63 | 0.9348 / 0.9296 / 0.9296 | 0.1971 | 894.7s |