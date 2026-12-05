# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-06 01:54:53  
**Run Name:** `organamnist_128x128_dirichlet_0.3_fedsld_mobilenet_v3_small_3` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `44` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **ORGANAMNIST**
- **Partition = dirichlet_0.3:** **Client BTA:** **FEDSLD** = **92.74%** (R39 / R53) | **Server Global:** **FEDSLD** = **92.74%** (R39 / R53)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **organamnist** | `mobilenet_v3_small` | 1,529,131 | 5973.2 KB | `sgd` | No | **FEDSLD** | `dirichlet_0.3` | **92.74%** | R39 / R53 | 0.9267 / 0.9212 / 0.9234 | **93.16%** | R39 / R73 | 0.2161 | **92.74%** | R39 / R53 | 0.9267 / 0.9212 / 0.9234 | 0.2161 | 2523.4s |