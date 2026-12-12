# Paper examples and results

From the repository root, install TorchSTPP in a Python environment with CUDA-enabled PyTorch, then run the smallest paper example:

```bash
python -m pip install -e .
python -m torchstpp examples/paper/configs/E5_qtm3d_relocated_n001000.toml
```

This fits the 992-event QTM subset in double precision. Compare its final negative log-likelihood (approximately 1165.15875) with [the archived runs](results/runs.csv). Outputs go under `examples/paper/output/<run>`. Use a fresh output directory for each repeat. For a finite-source example use `E6_grid_xyz_r1.toml` in the same command and allow sufficient GPU memory. For CPU-only installations the repository also includes a small example: `python examples/custom_etas3d.py examples/custom_etas3d.toml`.

| Run prefix | Experiment |
|---|---|
| E2 | Noto 3D point-source checkpoint comparison and finite-source direct/FFT smoothing |
| E3 | Noto point- and finite-source fits with 1–4 GPUs. Fixed-block and pair-budget runs have separate labels. |
| E5 | Seven relocated Southern California QTM subsets, 992–120,705 events |
| E6 | Noto finite-source spacing sensitivity, 2,360–145,087 patches. The three r1 runs represent the same reference spacing. |

For multi-GPU runs use the distributed launcher. Match the GPU count, pair budget and alignment in `results/runs.csv`. For example:

```bash
torchrun --standalone --nproc-per-node=4 examples/distributed_exact_likelihood.py examples/paper/configs/E3_finite_scaling_w4.toml --pair-budget 16000000 --source-alignment 32 --write-output
```

## Data and provenance

The Noto inputs come from the JMA catalog used by [Guo et al. (2025)](https://doi.org/10.1029/2025JB031544) and the accompanying [Guo reference archive](https://doi.org/10.5281/zenodo.15004475). The finite-source effective catalog omits the first physical record of the reference finite-source file to match the reference fit. After filtering, the point and finite catalogs contain 15,294 and 15,293 events. The grid files contain the source geometry for each spacing.

The QTM CSVs are magnitude-selected, relocated subsets of the **12-MAD** catalog of Ross, Trugman, Hauksson and Shearer (2019), distributed by the [Southern California Earthquake Data Center](https://scedc.caltech.edu/eq-catalogs/qtm.html). Please cite the original study and acknowledge [SCSN](https://doi.org/10.7914/SN/CI) and [SCEDC](https://doi.org/10.7909/C3WD3xH1) when using these data. Third-party data retain their original attribution and terms.

## Comparing results

The config stem identifies its row in `results/runs.csv` and its fitted parameters in `results/parameters/`. Fit time is in seconds and peak allocated GPU memory in bytes. Convergence flags are copied from the recorded fits. Completing the iteration schedule and satisfying the stopping criteria are distinct outcomes. Numerical results can vary slightly with hardware and library versions.

The [figure data](results/figures/) include CPU MPI and GPU timings (Fig. 5), finite-source resource use (Fig. 7), direct-event attribution and cumulative counts (Fig. 8), and native and common-grid productivity densities (Fig. 9). The E5 rows supply the catalog-size scaling results (Fig. 6). The Noto and QTM observations used for the catalog overview are in `data/`.
