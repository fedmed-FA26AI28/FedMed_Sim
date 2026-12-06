# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-06 12:32:58  
**Run Name:** `bloodmnist_128x128_dirichlet_0.3_fedsol_mobilenet_v3_small_2` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `43` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **BLOODMNIST**
- **Partition = dirichlet_0.3:** **Client BTA:** **FEDSOL** = **91.26%** (R67 / R68) | **Server Global:** **FEDSOL** = **91.26%** (R67 / R68)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **bloodmnist** | `mobilenet_v3_small` | 1,526,056 | 5961.2 KB | `sgd` | No | **FEDSOL** | `dirichlet_0.3` | **91.26%** | R67 / R68 | 0.9088 / 0.9239 / 0.9069 | **91.64%** | R67 / R68 | 0.2588 | **91.26%** | R67 / R68 | 0.9088 / 0.9239 / 0.9069 | 0.2589 | 1230.2s |