# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-08 02:10:53  
**Run Name:** `pathmnist_128x128_practical_fedsol_mobilenet_v3_small_1` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `42` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **PATHMNIST**
- **Partition = practical:** **Client BTA:** **FEDSOL** = **86.82%** (R80 / R78) | **Server Global:** **FEDSOL** = **86.80%** (R80 / R78)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **pathmnist** | `mobilenet_v3_small` | 1,527,081 | 5965.2 KB | `sgd` | No | **FEDSOL** | `practical` | **86.82%** | R80 / R78 | 0.8488 / 0.8328 / 0.8222 | **86.55%** | R73 / R56 | 0.5315 | **86.80%** | R80 / R78 | 0.8489 / 0.8325 / 0.8218 | 0.5316 | 9111.2s |