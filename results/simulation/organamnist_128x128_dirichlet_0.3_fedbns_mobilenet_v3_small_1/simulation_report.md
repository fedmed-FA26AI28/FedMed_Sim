# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-06 07:50:44  
**Run Name:** `organamnist_128x128_dirichlet_0.3_fedbns_mobilenet_v3_small_1` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `42` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **ORGANAMNIST**
- **Partition = dirichlet_0.3:** **Client BTA:** **FEDBNS** = **95.53%** (R48 / R77) | **Server Global:** **FEDBNS** = **93.74%** (R37 / R77)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **organamnist** | `mobilenet_v3_small` | 1,529,131 | 5973.2 KB | `sgd` | No | **FEDBNS** | `dirichlet_0.3` | **95.53%** | R48 / R77 | 0.9569 / 0.9428 / 0.9490 | **95.39%** | R50 / R75 | 0.1976 | **93.74%** | R37 / R77 | 0.9409 / 0.9283 / 0.9339 | 0.5260 | 3140.0s |