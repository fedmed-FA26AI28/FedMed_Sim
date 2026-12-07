# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-07 14:05:09  
**Run Name:** `pathmnist_128x128_practical_scaffold_mobilenet_v3_small_2` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `43` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **PATHMNIST**
- **Partition = practical:** **Client BTA:** **SCAFFOLD** = **87.27%** (R14 / R21) | **Server Global:** **SCAFFOLD** = **87.26%** (R14 / R21)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **pathmnist** | `mobilenet_v3_small` | 1,527,081 | 5965.2 KB | `sgd` | No | **SCAFFOLD** | `practical` | **87.27%** | R14 / R21 | 0.8317 / 0.8401 / 0.8286 | **86.01%** | R14 / R21 | 0.5762 | **87.26%** | R14 / R21 | 0.8318 / 0.8400 / 0.8285 | 0.5761 | 6103.0s |