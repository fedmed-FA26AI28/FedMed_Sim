# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-08 02:21:03  
**Run Name:** `pathmnist_128x128_dirichlet_0.1_scaffold_mobilenet_v3_small_3` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `44` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **PATHMNIST**
- **Partition = dirichlet_0.1:** **Client BTA:** **SCAFFOLD** = **80.57%** (R30 / R35) | **Server Global:** **SCAFFOLD** = **80.58%** (R30 / R35)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **pathmnist** | `mobilenet_v3_small` | 1,527,081 | 5965.2 KB | `sgd` | No | **SCAFFOLD** | `dirichlet_0.1` | **80.57%** | R30 / R35 | 0.7845 / 0.7863 / 0.7539 | **82.23%** | R35 / R35 | 0.6161 | **80.58%** | R30 / R35 | 0.7846 / 0.7864 / 0.7540 | 0.6164 | 6654.3s |