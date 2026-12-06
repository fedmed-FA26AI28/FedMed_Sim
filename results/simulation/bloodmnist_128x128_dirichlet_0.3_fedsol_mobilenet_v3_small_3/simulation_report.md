# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-06 12:53:18  
**Run Name:** `bloodmnist_128x128_dirichlet_0.3_fedsol_mobilenet_v3_small_3` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `44` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **BLOODMNIST**
- **Partition = dirichlet_0.3:** **Client BTA:** **FEDSOL** = **90.85%** (R79 / R80) | **Server Global:** **FEDSOL** = **90.85%** (R79 / R80)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **bloodmnist** | `mobilenet_v3_small` | 1,526,056 | 5961.2 KB | `sgd` | No | **FEDSOL** | `dirichlet_0.3` | **90.85%** | R79 / R80 | 0.9171 / 0.9186 / 0.9088 | **92.02%** | R80 / R80 | 0.2855 | **90.85%** | R79 / R80 | 0.9171 / 0.9186 / 0.9088 | 0.2854 | 1201.8s |