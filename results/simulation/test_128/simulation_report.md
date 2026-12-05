# FedMedAI Simulation Benchmark Report

**Generated At:** 2026-12-03 18:57:50  
**Run Name:** `test_128` | **Model:** `baseline_bn` | **Image Size:** `28x28` | **Seed:** `42` | **Rounds:** 10 | **Clients:** 4 | **Local Epochs:** 5 | **LR Mode:** `fixed` | **Local Test:** `Enabled`  

---

## 1. Executive Summary

### Dataset: **BLOODMNIST**
- **Partition = dirichlet_0.3:** **[BEST] FEDAVG** achieved **89.74%** accuracy in Round 10 (runtime: 79.2s).

---
## 2. Full Simulation Results Matrix

| Dataset | Model | Params | Weight | Opt | Aug | Strategy | Partition | Final Acc (%) | Best Acc (%) | BMCTA (%) | BMCTA Loss | BTA (%) | Best Round | Final Loss | Total Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **bloodmnist** | `baseline_bn` | 570,396 | 2228.1 KB | `sgd` | No | **FEDAVG** | `dirichlet_0.3` | 89.74% | **89.74%** | **88.25%** (R10) | 0.3012 | **89.74%** (R10) | R10 | 0.2746 | 79.2s |