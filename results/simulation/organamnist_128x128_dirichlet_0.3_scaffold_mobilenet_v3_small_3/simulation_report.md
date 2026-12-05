# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-05 23:47:43  
**Run Name:** `organamnist_128x128_dirichlet_0.3_scaffold_mobilenet_v3_small_3` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `44` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **ORGANAMNIST**
- **Partition = dirichlet_0.3:** **Client BTA:** **SCAFFOLD** = **93.14%** (R16 / R63) | **Server Global:** **SCAFFOLD** = **93.13%** (R16 / R63)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **organamnist** | `mobilenet_v3_small` | 1,529,131 | 5973.2 KB | `sgd` | No | **SCAFFOLD** | `dirichlet_0.3` | **93.14%** | R16 / R63 | 0.9286 / 0.9236 / 0.9253 | **93.60%** | R16 / R63 | 0.2458 | **93.13%** | R16 / R63 | 0.9285 / 0.9235 / 0.9252 | 0.2458 | 2693.8s |