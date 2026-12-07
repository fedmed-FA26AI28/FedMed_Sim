# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-08 00:29:45  
**Run Name:** `pathmnist_128x128_dirichlet_0.1_scaffold_mobilenet_v3_small_2` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `43` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **PATHMNIST**
- **Partition = dirichlet_0.1:** **Client BTA:** **SCAFFOLD** = **71.57%** (R49 / R67) | **Server Global:** **SCAFFOLD** = **71.59%** (R49 / R67)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **pathmnist** | `mobilenet_v3_small` | 1,527,081 | 5965.2 KB | `sgd` | No | **SCAFFOLD** | `dirichlet_0.1` | **71.57%** | R49 / R67 | 0.7161 / 0.6897 / 0.6458 | **72.80%** | R34 / R74 | 0.8396 | **71.59%** | R49 / R67 | 0.7164 / 0.6898 / 0.6459 | 0.8400 | 6655.8s |