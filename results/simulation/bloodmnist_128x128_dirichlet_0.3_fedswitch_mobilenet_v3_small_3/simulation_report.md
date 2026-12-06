# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-06 11:51:58  
**Run Name:** `bloodmnist_128x128_dirichlet_0.3_fedswitch_mobilenet_v3_small_3` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `44` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **BLOODMNIST**
- **Partition = dirichlet_0.3:** **Client BTA:** **FEDSWITCH** = **94.36%** (R79 / R80) | **Server Global:** **FEDSWITCH** = **94.39%** (R79 / R80)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **bloodmnist** | `mobilenet_v3_small` | 1,526,056 | 5961.2 KB | `sgd` | No | **FEDSWITCH** | `dirichlet_0.3` | **94.36%** | R79 / R80 | 0.9430 / 0.9416 / 0.9407 | **94.64%** | R80 / R80 | 0.1718 | **94.39%** | R79 / R80 | 0.9432 / 0.9421 / 0.9411 | 0.1719 | 881.2s |