# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-08 14:06:58  
**Run Name:** `pathmnist_128x128_dirichlet_0.1_fedsol_mobilenet_v3_small_3` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `44` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **PATHMNIST**
- **Partition = dirichlet_0.1:** **Client BTA:** **FEDSOL** = **78.06%** (R31 / R37) | **Server Global:** **FEDSOL** = **78.05%** (R31 / R37)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **pathmnist** | `mobilenet_v3_small` | 1,527,081 | 5965.2 KB | `sgd` | No | **FEDSOL** | `dirichlet_0.1` | **78.06%** | R31 / R37 | 0.7388 / 0.7248 / 0.7035 | **78.42%** | R31 / R75 | 0.7958 | **78.05%** | R31 / R37 | 0.7384 / 0.7245 / 0.7031 | 0.7956 | 8745.3s |