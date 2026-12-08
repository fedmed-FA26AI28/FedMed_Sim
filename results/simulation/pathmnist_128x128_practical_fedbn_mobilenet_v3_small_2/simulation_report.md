# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-08 07:41:54  
**Run Name:** `pathmnist_128x128_practical_fedbn_mobilenet_v3_small_2` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `43` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **PATHMNIST**
- **Partition = practical:** **Client BTA:** **FEDBN** = **95.35%** (R80 / R77) | **Server Global:** **FEDBN** = **89.51%** (R73 / R74)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **pathmnist** | `mobilenet_v3_small` | 1,527,081 | 5965.2 KB | `sgd` | No | **FEDBN** | `practical` | **95.35%** | R80 / R77 | 0.9358 / 0.9405 / 0.9367 | **92.74%** | R77 / R77 | 0.2296 | **89.51%** | R73 / R74 | 0.8744 / 0.8635 / 0.8559 | 1.4257 | 6156.6s |