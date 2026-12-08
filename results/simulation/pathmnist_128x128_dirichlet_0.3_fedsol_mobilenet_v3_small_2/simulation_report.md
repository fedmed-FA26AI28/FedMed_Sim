# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-08 18:40:03  
**Run Name:** `pathmnist_128x128_dirichlet_0.3_fedsol_mobilenet_v3_small_2` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `43` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **PATHMNIST**
- **Partition = dirichlet_0.3:** **Client BTA:** **FEDSOL** = **91.87%** (R36 / R74) | **Server Global:** **FEDSOL** = **91.88%** (R36 / R74)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **pathmnist** | `mobilenet_v3_small` | 1,527,081 | 5965.2 KB | `sgd` | No | **FEDSOL** | `dirichlet_0.3` | **91.87%** | R36 / R74 | 0.8869 / 0.8907 / 0.8868 | **90.77%** | R36 / R38 | 0.3318 | **91.88%** | R36 / R74 | 0.8872 / 0.8908 / 0.8870 | 0.3317 | 8320.5s |