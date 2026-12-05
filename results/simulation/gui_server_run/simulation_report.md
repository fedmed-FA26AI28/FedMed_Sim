# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-04 16:10:27  
**Run Name:** `gui_server_run` | **Model:** `baseline_bn` | **Image Size:** `28x28` | **Seed:** `42` | **Rounds:** 10 | **Clients:** 4 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **BLOODMNIST**
- **Partition = dirichlet_0.1:** **[BEST] FEDAVG** achieved **67.23%** accuracy in Round 8 (runtime: 85.6s).

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | Final Acc (%) | Best Acc (%) | BMCTA (%) | BMCTA Loss | BTA (%) | Best Round | Final Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **bloodmnist** | `baseline_bn` | 570,396 | 2228.1 KB | `sgd` | No | **FEDAVG** | `dirichlet_0.1` | 59.72% | **67.23%** | **64.11%** (R10) | 1.2021 | **67.23%** (R8) | R8 | 1.3256 | 85.6s |