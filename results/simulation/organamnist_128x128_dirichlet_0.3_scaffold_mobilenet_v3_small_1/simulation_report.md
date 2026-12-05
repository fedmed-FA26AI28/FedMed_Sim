# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-05 22:19:38  
**Run Name:** `organamnist_128x128_dirichlet_0.3_scaffold_mobilenet_v3_small_1` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `42` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **ORGANAMNIST**
- **Partition = dirichlet_0.3:** **Client BTA:** **SCAFFOLD** = **93.26%** (R33 / R73) | **Server Global:** **SCAFFOLD** = **93.26%** (R33 / R73)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **organamnist** | `mobilenet_v3_small` | 1,529,131 | 5973.2 KB | `sgd` | No | **SCAFFOLD** | `dirichlet_0.3` | **93.26%** | R33 / R73 | 0.9352 / 0.9280 / 0.9311 | **93.17%** | R30 / R73 | 0.2399 | **93.26%** | R33 / R73 | 0.9352 / 0.9280 / 0.9311 | 0.2399 | 2735.7s |