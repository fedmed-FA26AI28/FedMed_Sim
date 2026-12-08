# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-08 09:25:02  
**Run Name:** `pathmnist_128x128_practical_fedbn_mobilenet_v3_small_3` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `44` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **PATHMNIST**
- **Partition = practical:** **Client BTA:** **FEDBN** = **93.31%** (R80 / R78) | **Server Global:** **FEDBN** = **87.67%** (R69 / R78)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **pathmnist** | `mobilenet_v3_small` | 1,527,081 | 5965.2 KB | `sgd` | No | **FEDBN** | `practical` | **93.31%** | R80 / R78 | 0.9129 / 0.9039 / 0.9047 | **88.55%** | R69 / R78 | 0.4223 | **87.67%** | R69 / R78 | 0.8275 / 0.8223 / 0.8211 | 1.5309 | 6080.5s |