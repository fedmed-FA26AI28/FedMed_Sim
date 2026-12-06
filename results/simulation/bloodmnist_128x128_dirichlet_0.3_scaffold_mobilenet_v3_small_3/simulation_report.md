# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-06 10:21:53  
**Run Name:** `bloodmnist_128x128_dirichlet_0.3_scaffold_mobilenet_v3_small_3` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `44` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **BLOODMNIST**
- **Partition = dirichlet_0.3:** **Client BTA:** **SCAFFOLD** = **94.01%** (R80 / R80) | **Server Global:** **SCAFFOLD** = **93.98%** (R80 / R80)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **bloodmnist** | `mobilenet_v3_small` | 1,526,056 | 5961.2 KB | `sgd` | No | **SCAFFOLD** | `dirichlet_0.3` | **94.01%** | R80 / R80 | 0.9357 / 0.9403 / 0.9360 | **94.06%** | R80 / R80 | 0.1744 | **93.98%** | R80 / R80 | 0.9355 / 0.9398 / 0.9356 | 0.1744 | 935.3s |