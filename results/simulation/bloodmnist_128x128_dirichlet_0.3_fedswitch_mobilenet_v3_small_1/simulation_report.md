# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-06 11:21:38  
**Run Name:** `bloodmnist_128x128_dirichlet_0.3_fedswitch_mobilenet_v3_small_1` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `42` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **BLOODMNIST**
- **Partition = dirichlet_0.3:** **Client BTA:** **FEDSWITCH** = **94.80%** (R46 / R68) | **Server Global:** **FEDSWITCH** = **94.80%** (R46 / R68)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **bloodmnist** | `mobilenet_v3_small` | 1,526,056 | 5961.2 KB | `sgd` | No | **FEDSWITCH** | `dirichlet_0.3` | **94.80%** | R46 / R68 | 0.9452 / 0.9440 / 0.9445 | **95.24%** | R46 / R62 | 0.1550 | **94.80%** | R46 / R68 | 0.9452 / 0.9440 / 0.9445 | 0.1549 | 851.8s |