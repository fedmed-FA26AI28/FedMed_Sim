# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-06 10:05:57  
**Run Name:** `bloodmnist_128x128_dirichlet_0.3_scaffold_mobilenet_v3_small_2` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `43` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **BLOODMNIST**
- **Partition = dirichlet_0.3:** **Client BTA:** **SCAFFOLD** = **95.09%** (R38 / R54) | **Server Global:** **SCAFFOLD** = **95.09%** (R38 / R54)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **bloodmnist** | `mobilenet_v3_small` | 1,526,056 | 5961.2 KB | `sgd` | No | **SCAFFOLD** | `dirichlet_0.3` | **95.09%** | R38 / R54 | 0.9456 / 0.9531 / 0.9491 | **95.86%** | R38 / R54 | 0.1468 | **95.09%** | R38 / R54 | 0.9456 / 0.9531 / 0.9491 | 0.1468 | 959.6s |