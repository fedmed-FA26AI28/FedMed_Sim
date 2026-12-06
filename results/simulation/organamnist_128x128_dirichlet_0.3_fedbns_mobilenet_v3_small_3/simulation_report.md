# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-06 09:32:29  
**Run Name:** `organamnist_128x128_dirichlet_0.3_fedbns_mobilenet_v3_small_3` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `44` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **ORGANAMNIST**
- **Partition = dirichlet_0.3:** **Client BTA:** **FEDBNS** = **94.75%** (R64 / R79) | **Server Global:** **FEDBNS** = **93.15%** (R48 / R75)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **organamnist** | `mobilenet_v3_small` | 1,529,131 | 5973.2 KB | `sgd` | No | **FEDBNS** | `dirichlet_0.3` | **94.75%** | R64 / R79 | 0.9468 / 0.9387 / 0.9424 | **94.98%** | R64 / R79 | 0.2425 | **93.15%** | R48 / R75 | 0.9317 / 0.9246 / 0.9278 | 0.6289 | 3100.6s |