# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-06 00:31:46  
**Run Name:** `organamnist_128x128_dirichlet_0.3_fedsld_mobilenet_v3_small_1` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `42` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **ORGANAMNIST**
- **Partition = dirichlet_0.3:** **Client BTA:** **FEDSLD** = **93.04%** (R54 / R62) | **Server Global:** **FEDSLD** = **93.04%** (R54 / R62)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **organamnist** | `mobilenet_v3_small` | 1,529,131 | 5973.2 KB | `sgd` | No | **FEDSLD** | `dirichlet_0.3` | **93.04%** | R54 / R62 | 0.9313 / 0.9236 / 0.9264 | **92.82%** | R54 / R55 | 0.2395 | **93.04%** | R54 / R62 | 0.9313 / 0.9237 / 0.9265 | 0.2395 | 2600.8s |