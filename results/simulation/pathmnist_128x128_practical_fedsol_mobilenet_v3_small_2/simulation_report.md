# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-08 04:28:32  
**Run Name:** `pathmnist_128x128_practical_fedsol_mobilenet_v3_small_2` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `43` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **PATHMNIST**
- **Partition = practical:** **Client BTA:** **FEDSOL** = **84.65%** (R50 / R70) | **Server Global:** **FEDSOL** = **84.69%** (R50 / R70)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **pathmnist** | `mobilenet_v3_small` | 1,527,081 | 5965.2 KB | `sgd` | No | **FEDSOL** | `practical` | **84.65%** | R50 / R70 | 0.7916 / 0.7838 / 0.7794 | **82.75%** | R17 / R70 | 0.7696 | **84.69%** | R50 / R70 | 0.7923 / 0.7843 / 0.7800 | 0.7700 | 8235.3s |