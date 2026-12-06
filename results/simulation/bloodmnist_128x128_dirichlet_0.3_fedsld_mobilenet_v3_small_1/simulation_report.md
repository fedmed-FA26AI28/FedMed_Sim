# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-06 10:36:43  
**Run Name:** `bloodmnist_128x128_dirichlet_0.3_fedsld_mobilenet_v3_small_1` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `42` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **BLOODMNIST**
- **Partition = dirichlet_0.3:** **Client BTA:** **FEDSLD** = **95.82%** (R47 / R74) | **Server Global:** **FEDSLD** = **95.82%** (R47 / R74)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **bloodmnist** | `mobilenet_v3_small` | 1,526,056 | 5961.2 KB | `sgd` | No | **FEDSLD** | `dirichlet_0.3` | **95.82%** | R47 / R74 | 0.9544 / 0.9590 / 0.9563 | **96.21%** | R47 / R74 | 0.1353 | **95.82%** | R47 / R74 | 0.9544 / 0.9590 / 0.9563 | 0.1354 | 851.8s |