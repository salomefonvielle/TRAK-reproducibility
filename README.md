# TRAK: a reproducibility study

Student project for the course *Fundamentals of reproducible research and free software*, taught by Miguel Colom (Centre Borelli, ENS Paris-Saclay), in the MVA master (2026-2027).
Authors: Rémi Moysan, Jeanne Treyer, Salomé Fonvielle.

We study the reproducibility of [TRAK](https://github.com/MadryLab/trak), a data attribution library developed at the Madry Lab (MIT), described in:

> S. M. Park, K. Georgiev, A. Ilyas, G. Leclerc, A. Madry. *TRAK: Attributing Model Behavior at Scale.* ICML 2023. [arXiv:2303.14186](https://arxiv.org/abs/2303.14186)

## Contents

| Path | Description |
|---|---|
| `notebook/TRAK_reproducibility_experiment.ipynb` | Our experiments, with their outputs (see below). |
| `requirements.txt` | Versions of the main packages of our run (partial list, see its header). |
| `environment.md` | Hardware and main versions of our run. |
| `patches/fast_jl_arch_7.5.patch` | The one-line change to `fast_jl/setup.py` needed to build it with CUDA 13. |
| `report/` | LaTeX sources of our report. |
| `presentation/` | LaTeX (Beamer) sources of our presentation. |

## The notebook

| Part | Content |
|---|---|
| 0 | Installation of TRAK: the documented command fails on a current environment; our fixes. |
| 1 | The authors' CIFAR-10 quickstart, code unchanged. |
| 2 | Reading the scores: LDS image by image, the frog example. |
| 3 | Paper versus code: effect of the differences between Algorithm 1 and the library, and uncertainty of these measurements. |
| 4 | Repeatability with a fixed seed. |
| 5 | LDS of the scores precomputed by the authors with 1, 10 and 100 models. |
| 6 | Summary of the results. |

## How to rerun it

Open the notebook in Google Colab directly from GitHub:
<https://colab.research.google.com/github/salomefonvielle/TRAK-reproducibility/blob/main/notebook/TRAK_reproducibility_experiment.ipynb>

The parts do not all run in the same session:

| Parts | Session | Hardware | Time |
|---|---|---|---|
| 0, 1, 2, 3 | one session, in this order | T4 GPU | about 1 hour |
| 0, 4 | a fresh session | T4 GPU | about 50 minutes |
| 5 | any session | CPU | a few minutes |

Versions are pinned (`traker==0.3.2`, `fast_jl==0.1.3`, TRAK repository at commit `35f8446`). The GPU architecture in the patch (7.5, for a T4) must be adapted to other GPUs. The notebook downloads CIFAR-10 from its original server and the authors' reference files from Dropbox; neither is redistributed here, since the authors' files come with no license.

The authors' notebook sets no random seed, so parts 1 to 3 give slightly different results from one run to another; part 4 shows that the pipeline is repeatable bit for bit once the seed is fixed.

## Licenses

- Our code and notebook: MIT License (see `LICENSE`).
- Our report and presentation: [Creative Commons Attribution 4.0 (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
- TRAK is released by its authors under the MIT License (Copyright (c) 2023 Madry Lab). The patch in `patches/` modifies one line of their code and remains under their license.

## How to cite

See `CITATION.cff`, or the "Cite this repository" button on GitHub.
