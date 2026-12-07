# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-07 20:46:41  
**Run Name:** `pathmnist_128x128_dirichlet_0.3_scaffold_mobilenet_v3_small_3` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `44` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **PATHMNIST**
- **Partition = dirichlet_0.3:** **Client BTA:** **SCAFFOLD** = **92.73%** (R24 / R40) | **Server Global:** **SCAFFOLD** = **92.76%** (R24 / R40)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **pathmnist** | `mobilenet_v3_small` | 1,527,081 | 5965.2 KB | `sgd` | No | **SCAFFOLD** | `dirichlet_0.3` | **92.73%** | R24 / R40 | 0.9127 / 0.8973 / 0.8972 | **92.56%** | R24 / R40 | 0.2438 | **92.76%** | R24 / R40 | 0.9128 / 0.8977 / 0.8975 | 0.2436 | 5916.5s |