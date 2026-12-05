# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-04 09:56:36  
**Run Name:** `1` | **Model:** `baseline_bn` | **Image Size:** `28x28` | **Seed:** `42` | **Rounds:** 10 | **Clients:** 4 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **BLOODMNIST**
- **Partition = dirichlet_0.1:** **[BEST] FEDSWITCH** achieved **63.58%** accuracy in Round 7 (runtime: 85.1s).

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | Final Acc (%) | Best Acc (%) | BMCTA (%) | BMCTA Loss | BTA (%) | Best Round | Final Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **bloodmnist** | `baseline_bn` | 570,396 | 2228.1 KB | `sgd` | No | **FEDSWITCH** | `dirichlet_0.1` | 53.99% | **63.58%** | **59.32%** (R10) | 1.2942 | **63.58%** (R7) | R7 | 1.4267 | 85.1s |