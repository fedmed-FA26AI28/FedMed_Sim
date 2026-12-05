# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-06 03:20:10  
**Run Name:** `organamnist_128x128_dirichlet_0.3_fedswitch_mobilenet_v3_small_2` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `43` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **ORGANAMNIST**
- **Partition = dirichlet_0.3:** **Client BTA:** **FEDSWITCH** = **93.89%** (R30 / R66) | **Server Global:** **FEDSWITCH** = **93.89%** (R30 / R66)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **organamnist** | `mobilenet_v3_small` | 1,529,131 | 5973.2 KB | `sgd` | No | **FEDSWITCH** | `dirichlet_0.3` | **93.89%** | R30 / R66 | 0.9375 / 0.9328 / 0.9344 | **94.01%** | R31 / R66 | 0.2099 | **93.89%** | R30 / R66 | 0.9375 / 0.9328 / 0.9344 | 0.2098 | 2429.9s |