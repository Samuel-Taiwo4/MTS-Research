# MTS Research

**Samuel Taiwo Grace** · Industrial Mathematics · Research in progress

I study how physics-informed neural networks (PINNs) can approximate solutions of ordinary differential equations. The two applications here are damped harmonic motion and jerk-controlled camera motion. I use numerical benchmarks and sensitivity studies to investigate how the choice of trial solution and training constraints affects the learned trajectory.

## Reading guide

| Stage | Where to begin | What to look for |
| --- | --- | --- |
| Framework | [Combined framework](PINN_Framework_Polished.ipynb) | Overview and figure generation. Some cells draw on results generated later. |
| Oscillator | [SHM-00](PINN3.ipynb) → SHM-01 → SHM-02 → [SHM-03 corrected](SHM_03_Final_PINN_Development_and_Verification_CORRECTED.ipynb) | Independent numerical reference, baseline, refinement and verification. |
| Camera motion | [CAM-01](CAM_01_Final_PINN_Development%20%281%29.ipynb) → [CAM-02](CAM_02_Final_PINN_Verification_and_Benchmarking.ipynb) | Model development followed by verification and benchmarking. |
| Comparisons | PRE-02 → PRE-02B → PRE-03 → PRE-04 | Polynomial versus exponential constraints, camera comparison, decay parameter, collocation density and penalty sensitivity. |

## Working in Jupyter

1. Use a separate Python environment compatible with TensorFlow. From the repository folder, install the imported packages with `python -m pip install -r requirements.txt`.
2. Launch `jupyter lab` from that folder. Keep the notebooks together so relative paths resolve consistently.
3. Start with SHM-00. Check the configuration cells for source archives, run directories and model paths before each subsequent stage. Keep the generated files locally for later verification and comparison cells.

This is a source snapshot. Saved outputs, trained models, result archives, figures and manuscript files are excluded. Some steps depend on earlier local archives and may need paths set manually. Package versions are unpinned. The full pipeline has not been rerun from this snapshot.

## Notebook index

All 18 source notebooks are retained for traceability. Use the corrected SHM-03 for current work. Untitled is a scratch notebook. Its machine-specific working directory now uses the current folder.

| Notebook | Status |
| --- | --- |
| [CAM_01_Final_PINN_Development (1).ipynb](CAM_01_Final_PINN_Development%20%281%29.ipynb) | Research notebook |
| [CAM_02_Final_PINN_Verification_and_Benchmarking.ipynb](CAM_02_Final_PINN_Verification_and_Benchmarking.ipynb) | Research notebook |
| [PINN 1.ipynb](PINN%201.ipynb) | Earlier draft with cells that do not parse as plain Python |
| [PINN 2.ipynb](PINN%202.ipynb) | Earlier draft |
| [PINN3.ipynb](PINN3.ipynb) | Research notebook |
| [PINN_Framework_Polished.ipynb](PINN_Framework_Polished.ipynb) | Research notebook |
| [PINN_Research_Framework (1).ipynb](PINN_Research_Framework%20%281%29.ipynb) | Research notebook |
| [PINN_Research_Framework (2).ipynb](PINN_Research_Framework%20%282%29.ipynb) | Same source as PINN_Research_Framework (1).ipynb |
| [PINN_Research_Framework (3).ipynb](PINN_Research_Framework%20%283%29.ipynb) | Same source as PINN_Research_Framework (2).ipynb |
| [PRE_02_Polynomial_vs_Exponential_PINN.ipynb](PRE_02_Polynomial_vs_Exponential_PINN.ipynb) | Research notebook |
| [PRE_02B_Camera_Control_Reinforcement.ipynb](PRE_02B_Camera_Control_Reinforcement.ipynb) | Research notebook |
| [PRE_03_Decay_Parameter_Sensitivity.ipynb](PRE_03_Decay_Parameter_Sensitivity.ipynb) | Research notebook |
| [PRE_04_Collocation_and_Penalty_Sensitivity.ipynb](PRE_04_Collocation_and_Penalty_Sensitivity.ipynb) | Research notebook |
| [SHM_01_Baseline_PINN_Development.ipynb](SHM_01_Baseline_PINN_Development.ipynb) | Research notebook |
| [SHM_02_Refined_PINN_Development.ipynb](SHM_02_Refined_PINN_Development.ipynb) | Research notebook |
| [SHM_03_Final_PINN_Development_and_Verification.ipynb](SHM_03_Final_PINN_Development_and_Verification.ipynb) | Draft with a saved error in the original |
| [SHM_03_Final_PINN_Development_and_Verification_CORRECTED.ipynb](SHM_03_Final_PINN_Development_and_Verification_CORRECTED.ipynb) | Preferred SHM-03 version |
| [Untitled.ipynb](Untitled.ipynb) | Draft with a saved error in the original |

## Research status

These notebooks document work in progress. The manuscript is in preparation. The repository contains research code only. The manuscript, local result archives and trained models are excluded.
