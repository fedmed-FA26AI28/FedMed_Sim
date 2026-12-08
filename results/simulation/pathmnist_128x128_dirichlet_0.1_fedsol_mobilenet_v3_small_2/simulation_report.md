# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-08 11:40:48  
**Run Name:** `pathmnist_128x128_dirichlet_0.1_fedsol_mobilenet_v3_small_2` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `43` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **PATHMNIST**
- **Partition = dirichlet_0.1:** **Client BTA:** **FEDSOL** = **65.53%** (R70 / R70) | **Server Global:** **FEDSOL** = **65.47%** (R70 / R70)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **pathmnist** | `mobilenet_v3_small` | 1,527,081 | 5965.2 KB | `sgd` | No | **FEDSOL** | `dirichlet_0.1` | **65.53%** | R70 / R70 | 0.6786 / 0.6399 / 0.5758 | **66.59%** | R70 / R70 | 0.9200 | **65.47%** | R70 / R70 | 0.6781 / 0.6393 / 0.5752 | 0.9201 | 8799.2s |