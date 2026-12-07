# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-07 19:07:42  
**Run Name:** `pathmnist_128x128_dirichlet_0.3_scaffold_mobilenet_v3_small_2` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `43` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **PATHMNIST**
- **Partition = dirichlet_0.3:** **Client BTA:** **SCAFFOLD** = **90.36%** (R55 / R75) | **Server Global:** **SCAFFOLD** = **90.38%** (R55 / R75)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **pathmnist** | `mobilenet_v3_small` | 1,527,081 | 5965.2 KB | `sgd` | No | **SCAFFOLD** | `dirichlet_0.3` | **90.36%** | R55 / R75 | 0.8667 / 0.8645 / 0.8598 | **89.27%** | R56 / R75 | 0.4701 | **90.38%** | R55 / R75 | 0.8671 / 0.8648 / 0.8600 | 0.4698 | 6166.1s |