# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-08 05:58:39  
**Run Name:** `pathmnist_128x128_practical_fedbn_mobilenet_v3_small_1` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `42` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **PATHMNIST**
- **Partition = practical:** **Client BTA:** **FEDBN** = **92.38%** (R72 / R72) | **Server Global:** **FEDBN** = **89.00%** (R61 / R61)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **pathmnist** | `mobilenet_v3_small` | 1,527,081 | 5965.2 KB | `sgd` | No | **FEDBN** | `practical` | **92.38%** | R72 / R72 | 0.9103 / 0.9048 / 0.9014 | **90.99%** | R60 / R72 | 0.4282 | **89.00%** | R61 / R61 | 0.8504 / 0.8530 / 0.8427 | 1.3068 | 6859.6s |