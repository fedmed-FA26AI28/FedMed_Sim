# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-06 02:39:18  
**Run Name:** `organamnist_128x128_dirichlet_0.3_fedswitch_mobilenet_v3_small_1` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `42` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **ORGANAMNIST**
- **Partition = dirichlet_0.3:** **Client BTA:** **FEDSWITCH** = **93.26%** (R31 / R57) | **Server Global:** **FEDSWITCH** = **93.27%** (R31 / R57)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **organamnist** | `mobilenet_v3_small` | 1,529,131 | 5973.2 KB | `sgd` | No | **FEDSWITCH** | `dirichlet_0.3` | **93.26%** | R31 / R57 | 0.9348 / 0.9272 / 0.9303 | **93.21%** | R31 / R57 | 0.2181 | **93.27%** | R31 / R57 | 0.9349 / 0.9273 / 0.9304 | 0.2181 | 2625.7s |