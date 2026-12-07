# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-08 06:46:20  
**Run Name:** `pathmnist_128x128_practical_fedsol_mobilenet_v3_small_3` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `44` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **PATHMNIST**
- **Partition = practical:** **Client BTA:** **FEDSOL** = **83.13%** (R53 / R53) | **Server Global:** **FEDSOL** = **83.12%** (R53 / R53)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **pathmnist** | `mobilenet_v3_small` | 1,527,081 | 5965.2 KB | `sgd` | No | **FEDSOL** | `practical` | **83.13%** | R53 / R53 | 0.7731 / 0.7744 / 0.7632 | **78.41%** | R49 / R53 | 0.6638 | **83.12%** | R53 / R53 | 0.7728 / 0.7742 / 0.7628 | 0.6636 | 8243.6s |