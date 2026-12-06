# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-06 13:45:33  
**Run Name:** `bloodmnist_128x128_dirichlet_0.3_fedbns_mobilenet_v3_small_3` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `44` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **BLOODMNIST**
- **Partition = dirichlet_0.3:** **Client BTA:** **FEDBNS** = **98.33%** (R60 / R74) | **Server Global:** **FEDBNS** = **95.26%** (R35 / R36)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **bloodmnist** | `mobilenet_v3_small` | 1,526,056 | 5961.2 KB | `sgd` | No | **FEDBNS** | `dirichlet_0.3` | **98.33%** | R60 / R74 | 0.9816 / 0.9800 / 0.9806 | **98.30%** | R72 / R74 | 0.0700 | **95.26%** | R35 / R36 | 0.9493 / 0.9493 / 0.9480 | 0.3254 | 1017.9s |