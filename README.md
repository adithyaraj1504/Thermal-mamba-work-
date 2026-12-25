# Thermal-mamba-work-

Jupyter notebooks for thermal / heat PDE operator learning and Mamba-based experiments.

## Repository Contents

### Core & Ablation Notebooks
- `thermal-mamba-v2.ipynb` — Main Thermal Mamba v2 experiments and evaluation.
- `vannila-mamba.ipynb` — Baseline Mamba implementation.
- `thermal-mamba-ic-1-gaussian-blobs.ipynb` — Initial condition study: Gaussian blobs.
- `thermal-mamba-ic-2-boxcar-step.ipynb` — Initial condition study: boxcar step.
- `thermal-mamba-ic-3-polynomial-bowl.ipynb` — Initial condition study: polynomial bowl.
- `thermal-mamba-ic-4-band-limited-smoothed-noise.ipynb` — Initial condition study: band-limited smoothed noise.
- `thermal-mamba-ic-5-checkerboard-tiles.ipynb` — Initial condition study: checkerboard tiles.

### Neural Operators & Baselines (Stride-16 / Heat PDE)
- `deeponet-stride-16.ipynb` — DeepONet baseline.
- `pi-deeponet-heat-pde-running-stride-16.ipynb` — Physics-informed DeepONet.
- `piti-deeponet-stride-16.ipynb` — PiTI-DeepONet variant.
- `fno-heat-pde-running-stride-16.ipynb` — Fourier Neural Operator (FNO) baseline.
- `siren-fno-all-heat-pde-stride-16.ipynb` — SIREN-FNO variant.
- `lno-heat-pde-running-stride-16.ipynb` — Laplace Neural Operator (LNO) baseline.
- `lmo-2d-all-heat-pde-stride-16.ipynb` — 2D LMO experiment.
- `ti-dno-all-pde-stride-16.ipynb` — TI-DNO variant.
- `ti-l-dno-all-pde-stride-16.ipynb` — TI-L-DNO variant.
- `operator-former-heat-pde.ipynb` — Operator Transformer baseline.
- `transolver-pde-stride-16.ipynb` — Transolver baseline.

## Environment & Execution Notes
- Designed for GPU-backed Jupyter / Kaggle / Colab workflows (mixed-precision `AMP` during training where applicable, FP32 for evaluation).
- Keep large checkpoints (`*.pt`, `*.pth`, `*.ckpt`), caches, and raw dataset dumps out of version control.
