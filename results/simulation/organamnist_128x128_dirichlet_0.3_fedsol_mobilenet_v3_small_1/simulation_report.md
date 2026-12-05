# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-06 05:03:21  
**Run Name:** `organamnist_128x128_dirichlet_0.3_fedsol_mobilenet_v3_small_1` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `42` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **ORGANAMNIST**
- **Partition = dirichlet_0.3:** **Client BTA:** **FEDSOL** = **93.57%** (R37 / R57) | **Server Global:** **FEDSOL** = **93.57%** (R37 / R57)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **organamnist** | `mobilenet_v3_small` | 1,529,131 | 5973.2 KB | `sgd` | No | **FEDSOL** | `dirichlet_0.3` | **93.57%** | R37 / R57 | 0.9413 / 0.9281 / 0.9339 | **93.41%** | R37 / R50 | 0.2204 | **93.57%** | R37 / R57 | 0.9413 / 0.9281 / 0.9339 | 0.2204 | 3545.9s |