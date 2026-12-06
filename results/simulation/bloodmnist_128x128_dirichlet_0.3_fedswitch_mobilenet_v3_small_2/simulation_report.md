# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-06 11:36:58  
**Run Name:** `bloodmnist_128x128_dirichlet_0.3_fedswitch_mobilenet_v3_small_2` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `43` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **BLOODMNIST**
- **Partition = dirichlet_0.3:** **Client BTA:** **FEDSWITCH** = **95.24%** (R56 / R56) | **Server Global:** **FEDSWITCH** = **95.21%** (R56 / R56)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **bloodmnist** | `mobilenet_v3_small` | 1,526,056 | 5961.2 KB | `sgd` | No | **FEDSWITCH** | `dirichlet_0.3` | **95.24%** | R56 / R56 | 0.9477 / 0.9561 / 0.9515 | **96.22%** | R56 / R56 | 0.1499 | **95.21%** | R56 / R56 | 0.9477 / 0.9560 / 0.9514 | 0.1501 | 901.7s |