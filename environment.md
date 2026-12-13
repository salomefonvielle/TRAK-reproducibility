# Environment of our run

- Dates: December 12, 2026 (first run and seeded runs) and December 13, 2026 (second run)
- Platform: Google Colab
- GPU: NVIDIA Tesla T4 (15 GB), driver 580.82.07
- CUDA: 13.0 (nvcc V13.0.88)
- Python: 3.13
- PyTorch: 2.14.1+cu130
- NumPy: 2.4.6
- traker: 0.3.2 (PyPI)
- fast_jl: 0.1.3, built from the GitHub repository at commit `35f8446` (November 18, 2024), with the patch in `patches/`
- pip: 26.2.2

The versions of 34 packages of the second run, read from its installation logs, are in `requirements.txt`. For a complete list, run the cell "Record the exact environment of this run" of the notebook (part 0), which calls `pip freeze`.
