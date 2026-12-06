# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-06 08:40:18  
**Run Name:** `organamnist_128x128_dirichlet_0.3_fedbns_mobilenet_v3_small_2` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `43` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **ORGANAMNIST**
- **Partition = dirichlet_0.3:** **Client BTA:** **FEDBNS** = **95.21%** (R61 / R76) | **Server Global:** **FEDBNS** = **93.71%** (R24 / R75)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **organamnist** | `mobilenet_v3_small` | 1,529,131 | 5973.2 KB | `sgd` | No | **FEDBNS** | `dirichlet_0.3` | **95.21%** | R61 / R76 | 0.9522 / 0.9440 / 0.9476 | **95.27%** | R61 / R76 | 0.2061 | **93.71%** | R24 / R75 | 0.9355 / 0.9320 / 0.9331 | 0.5486 | 2944.2s |