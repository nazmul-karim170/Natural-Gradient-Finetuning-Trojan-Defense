<h1 align="center">Efficient Backdoor Removal Through Natural Gradient Fine-tuning</h1>

<p align="center">
  <a href="https://arxiv.org/abs/2306.17441"><img src="https://img.shields.io/badge/arXiv-2306.17441-b31b1b.svg?logo=arXiv" alt="arXiv"></a>
  <img src="https://img.shields.io/badge/status-preprint-lightgrey" alt="preprint">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green" alt="MIT"></a>
</p>

<p align="center">
  <a href="https://nazmul-karim170.github.io/">Nazmul Karim</a><sup>†</sup>,
  Abdullah Al Arafat<sup>†</sup>,
  Umar Khalid,
  Zhishan Guo,
  Nazanin Rahnavard<br>
  <sup>†</sup>Equal contribution
</p>

<p align="center">
  <a href="https://arxiv.org/abs/2306.17441"><b>Paper (arXiv)</b></a> |
  <a href="#citation"><b>BibTeX</b></a>
</p>

> [!IMPORTANT]
> **This repository has no code.** It is the landing page for the NGF preprint (arXiv:2306.17441). The method was developed further in **FIP**, *Fisher Information guided Purification against Backdoor Attacks* (ACM CCS 2024). FIP also uses Fisher information to purify a backdoored model on a small clean set, and its code is released.
>
> To run a Fisher-information-based backdoor purification, use **[nazmul-karim170/FIP](https://github.com/nazmul-karim170/FIP)**. The related mask-based method **[NFT](https://github.com/nazmul-karim170/NFT)** (ECCV 2024) is also available.

**TL;DR.** Backdoored networks converge to *sharper* minima than benign ones. **NGF** purifies a backdoored model by fine-tuning **only one layer** (the last layer) on 1% clean data:
* A **natural-gradient** optimiser takes curvature-aware steps (preconditioned by the Fisher information matrix). It can reach a smooth minimum in this one-layer setting, where plain SGD does not.
* A **Fisher-weighted regulariser** keeps the parameters that matter for clean data close to their original values.

On CIFAR-10, NGF reduces the attack success rate (ASR) by **95.01%** on average, with a **3.33%** drop in clean accuracy (ACC), across 13 attacks (Table II).

## Method

<p align="center"><img src="docs/assets/ngf_method.svg" width="900" alt="NGF method overview"></p>

Each iteration of Algorithm 1 in the paper does the following:
1. It computes the loss `L = CE + (η/2) Σ_j diag(F(θ̄_L))_j (θ_L,j − θ̄_L,j)²`.
2. It updates `θ_L ← θ_L − α · F⁻¹ ∇_{θ_L} L`, where `F` is the Fisher information matrix of the last layer, recomputed at every iteration.
3. All other layers stay frozen.

## Results

**Table II (CIFAR-10 block)** of the paper, copied exactly. Each cell is **ASR / ACC (%)**, and the attacks use a 10% poison rate.

| Attack | No Defense | Vanilla FT | ANP | I-BAU | AWM | **NGF (ours)** |
|---|:-:|:-:|:-:|:-:|:-:|:-:|
| Benign | 0 / 95.21 | 0 / 92.28 | 0 / 93.98 | 0 / 93.56 | 0 / 93.80 | **0 / 94.10** |
| Badnets | 100 / 92.96 | 4.87 / 85.92 | 2.84 / 85.96 | 9.72 / 87.85 | 4.34 / 86.17 | **1.86 / 88.32** |
| Blend | 100 / 94.11 | 4.77 / 87.61 | 3.81 / 89.10 | 11.53 / 90.84 | 2.13 / 88.93 | **0.38 / 91.17** |
| Troj-one | 100 / 89.57 | 3.78 / 82.18 | 5.47 / 85.20 | 7.91 / 87.24 | 5.41 / 86.45 | **2.64 / 84.21** |
| Troj-all | 100 / 88.33 | 3.91 / 81.95 | 5.53 / 84.89 | 9.82 / 85.94 | 4.42 / 84.60 | **2.79 / 86.10** |
| SIG | 100 / 88.64 | 1.04 / 81.92 | 0.37 / 83.60 | 4.12 / 83.57 | 0.90 / 83.38 | **0.12 / 84.16** |
| Dyn-one | 100 / 92.52 | 4.73 / 88.61 | 1.78 / 86.26 | 10.48 / 89.16 | 3.35 / 88.41 | **1.17 / 90.97** |
| Dyn-all | 100 / 92.61 | 4.28 / 88.32 | 2.19 / 84.51 | 10.30 / 89.74 | 2.46 / 87.72 | **1.61 / 90.19** |
| CLB | 100 / 92.78 | 1.83 / 87.41 | 1.41 / 85.07 | 5.78 / 86.70 | 1.89 / 84.18 | **1.04 / 88.37** |
| CBA | 93.20 / 90.17 | 27.80 / 83.79 | 45.11 / 85.63 | 36.12 / 85.05 | 38.81 / 85.58 | **24.60 / 85.97** |
| FBA | 100 / 90.78 | 7.95 / 82.90 | 66.70 / 87.42 | 10.66 / 87.35 | 22.31 / 87.06 | **6.21 / 86.96** |
| WaNet | 98.64 / 92.29 | 5.81 / 86.70 | 3.18 / 89.24 | 10.72 / 85.94 | 2.96 / 89.45 | **2.38 / 89.65** |
| ISSBA | 99.80 / 92.80 | 6.76 / 85.42 | 3.82 / 89.20 | 12.48 / 90.03 | 4.57 / 89.59 | **4.24 / 90.18** |
| BPPA | 99.70 / 93.82 | 9.94 / 90.23 | 10.46 / 90.57 | 9.94 / 90.68 | 10.60 / 90.88 | **7.14 / 91.84** |
| **Avg. drop** | - | 92.61↓ / 6.03↓ | 87.59↓ / 4.98↓ | 87.82↓ / 3.95↓ | 91.32↓ / 4.53↓ | **95.01↓ / 3.33↓** |

Table II also reports results on GTSRB, Tiny-ImageNet and ImageNet. Other tables cover:

| Setting | Paper table |
|---|---|
| Comparison with SGD-based optimisers | Table III |
| Runtime | Table IV |
| Fine-tuning all layers | Table V |
| High poison rates (up to 50%) | Table VII |
| Validation-set size | Table VIII |

## Code

No implementation is published in this repository. The commands below use the released code of the follow-up work.

```bash
git clone https://github.com/nazmul-karim170/FIP.git      # Fisher-information-guided purification (CCS'24)
git clone https://github.com/nazmul-karim170/NFT.git      # neural mask fine-tuning (ECCV'24)
```

Each repository's README documents its environment, attack creation and purification commands.

## Citation

```bibtex
@article{karim2023efficient,
  title   = {Efficient Backdoor Removal Through Natural Gradient Fine-tuning},
  author  = {Karim, Nazmul and Arafat, Abdullah Al and Khalid, Umar and Guo, Zhishan and Rahnavard, Nazanin},
  journal = {arXiv preprint arXiv:2306.17441},
  year    = {2023}
}
```

If you use the released code, please also cite FIP:

```bibtex
@inproceedings{karim2024fisher,
  title     = {Fisher Information guided Purification against Backdoor Attacks},
  author    = {Karim, Nazmul and Arafat, Abdullah Al and Rakin, Adnan Siraj and Guo, Zhishan and Rahnavard, Nazanin},
  booktitle = {Proceedings of the 2024 ACM SIGSAC Conference on Computer and Communications Security (CCS)},
  year      = {2024},
  doi       = {10.1145/3658644.3690250}
}
```

## License

[MIT](LICENSE).
