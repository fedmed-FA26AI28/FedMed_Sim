# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-06 12:12:10  
**Run Name:** `bloodmnist_128x128_dirichlet_0.3_fedsol_mobilenet_v3_small_1` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `42` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **BLOODMNIST**
- **Partition = dirichlet_0.3:** **Client BTA:** **FEDSOL** = **95.56%** (R60 / R76) | **Server Global:** **FEDSOL** = **95.53%** (R60 / R76)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **bloodmnist** | `mobilenet_v3_small` | 1,526,056 | 5961.2 KB | `sgd` | No | **FEDSOL** | `dirichlet_0.3` | **95.56%** | R60 / R76 | 0.9535 / 0.9511 / 0.9516 | **95.99%** | R60 / R61 | 0.1404 | **95.53%** | R60 / R76 | 0.9533 / 0.9506 / 0.9513 | 0.1404 | 1176.8s |