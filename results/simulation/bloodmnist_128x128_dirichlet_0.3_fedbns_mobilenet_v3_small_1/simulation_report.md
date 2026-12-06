# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-06 13:10:28  
**Run Name:** `bloodmnist_128x128_dirichlet_0.3_fedbns_mobilenet_v3_small_1` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `42` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **BLOODMNIST**
- **Partition = dirichlet_0.3:** **Client BTA:** **FEDBNS** = **96.99%** (R55 / R62) | **Server Global:** **FEDBNS** = **94.71%** (R30 / R55)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **bloodmnist** | `mobilenet_v3_small` | 1,526,056 | 5961.2 KB | `sgd` | No | **FEDBNS** | `dirichlet_0.3` | **96.99%** | R55 / R62 | 0.9682 / 0.9619 / 0.9648 | **97.13%** | R55 / R62 | 0.1300 | **94.71%** | R30 / R55 | 0.9461 / 0.9400 / 0.9427 | 0.4663 | 992.9s |