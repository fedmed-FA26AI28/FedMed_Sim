# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-07 22:38:26  
**Run Name:** `pathmnist_128x128_dirichlet_0.1_scaffold_mobilenet_v3_small_1` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `42` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **PATHMNIST**
- **Partition = dirichlet_0.1:** **Client BTA:** **SCAFFOLD** = **81.10%** (R80 / R80) | **Server Global:** **SCAFFOLD** = **81.10%** (R80 / R80)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **pathmnist** | `mobilenet_v3_small` | 1,527,081 | 5965.2 KB | `sgd` | No | **SCAFFOLD** | `dirichlet_0.1` | **81.10%** | R80 / R80 | 0.7936 / 0.8013 / 0.7783 | **79.52%** | R80 / R80 | 0.5710 | **81.10%** | R80 / R80 | 0.7937 / 0.8013 / 0.7783 | 0.5702 | 6656.4s |