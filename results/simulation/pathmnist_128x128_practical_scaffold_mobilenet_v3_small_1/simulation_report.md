# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-07 12:23:02  
**Run Name:** `pathmnist_128x128_practical_scaffold_mobilenet_v3_small_1` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `42` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **PATHMNIST**
- **Partition = practical:** **Client BTA:** **SCAFFOLD** = **88.69%** (R26 / R69) | **Server Global:** **SCAFFOLD** = **88.68%** (R26 / R69)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **pathmnist** | `mobilenet_v3_small` | 1,527,081 | 5965.2 KB | `sgd` | No | **SCAFFOLD** | `practical` | **88.69%** | R26 / R69 | 0.8725 / 0.8461 / 0.8472 | **87.53%** | R33 / R69 | 0.4676 | **88.68%** | R26 / R69 | 0.8726 / 0.8463 / 0.8472 | 0.4679 | 6824.1s |