# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-06 13:28:14  
**Run Name:** `bloodmnist_128x128_dirichlet_0.3_fedbns_mobilenet_v3_small_2` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `43` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **BLOODMNIST**
- **Partition = dirichlet_0.3:** **Client BTA:** **FEDBNS** = **97.87%** (R61 / R73) | **Server Global:** **FEDBNS** = **95.62%** (R70 / R76)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **bloodmnist** | `mobilenet_v3_small` | 1,526,056 | 5961.2 KB | `sgd` | No | **FEDBNS** | `dirichlet_0.3` | **97.87%** | R61 / R73 | 0.9782 / 0.9757 / 0.9769 | **97.67%** | R70 / R71 | 0.0789 | **95.62%** | R70 / R76 | 0.9529 / 0.9561 / 0.9539 | 0.4055 | 1044.8s |