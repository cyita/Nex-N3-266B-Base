<div align="center">

<img src="assets/logo_sii.png" height="56">

# Nex-N3-266B-Base

*Shanghai Innovation Institute (SII)*

[![GitHub](https://img.shields.io/badge/GitHub-Nex--N3--266B--Base-181717?logo=github)](https://github.com/sii-nex/Nex-N3-266B-Base)

</div>

## Model Overview

**Nex-N3-266B-Base** is a Mixture-of-Experts (MoE) base model with **265.4B total parameters** and **13.8B activated parameters per token**, supporting up to a **1M-token context length**. It consists of **43 Transformer layers** (3 dense layers followed by 40 MoE layers), where each MoE layer contains **256 routed experts** (6 activated per token) and **1 shared expert**.

| Specification | Value |
|---|---|
| **Total Parameters** | 265.4B |
| **Activated Parameters** | 13.8B / token |
| **Transformer Layers** | 43 (3 dense + 40 MoE) |
| **Hidden Size** | 4,096 |
| **FFN Intermediate Size** | 14,336 (dense) / 2,048 (expert) |
| **Experts per MoE Layer** | 256 routed (6 active) + 1 shared |
| **Attention Pattern** | 2 SWA (window 128), then alternating 21 CSA / 20 HCA |
| **Attention Heads / Head Dim** | 64 / 512 |
| **Indexer** | 64 heads, head dim 128, top-512 |
| **Residual Connection** | Identity HC (expansion rate 4) |
| **Activation / Normalization** | SwiGLU / RMSNorm |
| **Vocabulary Size** | 129,280 |
| **Max Context Length** | 1,048,576 (1M) |
| **Weight Dtype** | BF16 |

## Release

- **Model (`Nex-N3-266B-Base`)**: Coming soon.
- **Tiny-SFT Dataset**: Coming soon.
- **Tech Report**: Coming soon.
