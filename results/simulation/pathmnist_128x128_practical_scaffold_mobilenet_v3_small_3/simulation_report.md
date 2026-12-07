# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-07 15:46:56  
**Run Name:** `pathmnist_128x128_practical_scaffold_mobilenet_v3_small_3` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `44` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **PATHMNIST**
- **Partition = practical:** **Client BTA:** **SCAFFOLD** = **85.47%** (R48 / R68) | **Server Global:** **SCAFFOLD** = **85.52%** (R48 / R68)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **pathmnist** | `mobilenet_v3_small` | 1,527,081 | 5965.2 KB | `sgd` | No | **SCAFFOLD** | `practical` | **85.47%** | R48 / R68 | 0.8074 / 0.8094 / 0.7974 | **81.17%** | R48 / R66 | 0.5590 | **85.52%** | R48 / R68 | 0.8083 / 0.8100 / 0.7981 | 0.5588 | 6084.6s |