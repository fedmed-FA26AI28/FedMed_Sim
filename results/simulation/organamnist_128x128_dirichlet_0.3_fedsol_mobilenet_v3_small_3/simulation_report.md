# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-06 06:57:37  
**Run Name:** `organamnist_128x128_dirichlet_0.3_fedsol_mobilenet_v3_small_3` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `44` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **ORGANAMNIST**
- **Partition = dirichlet_0.3:** **Client BTA:** **FEDSOL** = **93.71%** (R38 / R79) | **Server Global:** **FEDSOL** = **93.69%** (R38 / R79)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **organamnist** | `mobilenet_v3_small` | 1,529,131 | 5973.2 KB | `sgd` | No | **FEDSOL** | `dirichlet_0.3` | **93.71%** | R38 / R79 | 0.9351 / 0.9330 / 0.9332 | **94.06%** | R22 / R26 | 0.2170 | **93.69%** | R38 / R79 | 0.9350 / 0.9328 / 0.9331 | 0.2170 | 3460.4s |