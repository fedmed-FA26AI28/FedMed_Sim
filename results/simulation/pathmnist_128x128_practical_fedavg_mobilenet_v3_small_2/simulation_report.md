# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-08 04:03:40  
**Run Name:** `pathmnist_128x128_practical_fedavg_mobilenet_v3_small_2` | **Model:** `mobilenet_v3_small` | **Image Size:** `128x128` | **Seed:** `43` | **Rounds:** 80 | **Clients:** 12 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **PATHMNIST**
- **Partition = practical:** **Client BTA:** **FEDAVG** = **88.90%** (R23 / R23) | **Server Global:** **FEDAVG** = **88.93%** (R23 / R23)

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | BTA (%) | BTA Round (Conv/Best) | BTA P / R / F1 | BMCTA (%) | BMCTA Round (Conv/Best) | BTA Loss | Global Acc (%) | Global Round (Conv/Best) | Global P / R / F1 | Global Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **pathmnist** | `mobilenet_v3_small` | 1,527,081 | 5965.2 KB | `sgd` | No | **FEDAVG** | `practical` | **88.90%** | R23 / R23 | 0.8480 / 0.8583 / 0.8488 | **87.42%** | R38 / R23 | 0.4094 | **88.93%** | R23 / R23 | 0.8484 / 0.8585 / 0.8491 | 0.4093 | 6001.8s |