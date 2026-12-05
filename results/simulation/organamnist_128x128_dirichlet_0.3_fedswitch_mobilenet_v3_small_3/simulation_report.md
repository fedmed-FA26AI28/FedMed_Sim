# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-06 04:03:36  
**Run Name:** `organamnist_128x128_dirichlet_0.3_fedswitch_mobilenet_v3_small_3` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `44` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **ORGANAMNIST**
- **Partition = dirichlet_0.3:** **Client BTA:** **FEDSWITCH** = **93.04%** (R17 / R68) | **Server Global:** **FEDSWITCH** = **93.03%** (R17 / R69)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **organamnist** | `mobilenet_v3_small` | 1,529,131 | 5973.2 KB | `sgd` | No | **FEDSWITCH** | `dirichlet_0.3` | **93.04%** | R17 / R68 | 0.9323 / 0.9202 / 0.9254 | **93.36%** | R17 / R50 | 0.2394 | **93.03%** | R17 / R69 | 0.9279 / 0.9219 / 0.9243 | 0.2300 | 2583.0s |