# Explainable and Trustworthy Solar Power Forecasting
**Note:** the numbers reported in the paper come from `results/revision/`. The folder `results/main/` contains the output of the first version of the analysis and is kept for completeness; some of its values were superseded in the revision.
Code, data and result tables for the paper *Explainable and Trustworthy Solar Power Forecasting: Conformal Prediction Intervals with Stability-Tested SHAP Explanations* 

The pipeline forecasts PV power 3 h ahead with LightGBM, builds 90 % prediction intervals (raw quantile regression, split conformal, CQR, adaptive conformal inference and rolling calibration) and explains the forecasts with SHAP. The explanations are tested for stability (random seeds, left-out training years, 2 % input noise, physical monotonicity).

**Important:** the target is PV power *modelled* by PVGIS from ERA5 reanalysis for a 1 kWp system, not metered plant output. All results are for one site (Jodhpur, India); the revision adds five rolling-origin test years (2019-2023) at the same site.

## Repository layout
| Path | Content |
|---|---|
| `data/pvgis_raw.csv` | Jodhpur hourly PVGIS series 2015-2023 (see `data/README.md`) |
| `notebooks/01_main_experiments.ipynb` | Main pipeline for the 2023 test year: features, LightGBM and baselines, intervals, SHAP, stability tests, horizon sweep, figures of the paper |
| `notebooks/02_revision_experiments.ipynb` | Rolling-origin folds, paired tests, adaptive conformal inference, ablation of the previous-day feature, physical clear-sky smart persistence, Tables I-IV |
| `results/main/` | Tables and figures of the main notebook |
| `results/revision/` | Tables and figures written by the revision notebook (`tables/`, `figures/`) |

## How to run
1. Open a notebook in Google Colab (CPU is enough) or locally (`pip install -r requirements.txt`, then `jupyter lab`).
2. Put `data/pvgis_raw.csv` next to the notebook (Colab: upload it in the Files panel). Without it the notebooks try to download the data from the PVGIS API, which can be unavailable.
3. Run all cells. Random seeds are fixed (42). The revision notebook takes about 10-20 minutes on a CPU; set `FAST = True` at the top for a smoke test. To run only Jodhpur set `RUN_SITES = ["Jodhpur"]`.

## Mapping paper -> files
| Paper item | File |
|---|---|
| Table I (point accuracy, bootstrap CI) | `results/revision/tables/table_paper_I_point.csv` |
| Table II (interval quality) | `results/revision/tables/table_paper_II_intervals.csv` |
| Table III (adaptive calibration) | `table_adaptive_main.csv` (2023 fold) and `table_multisite_interval_summary.csv` (5-fold mean) |
| Table IV (ablation) | `table_ablation_summary.csv`, `table_ablation_stability.csv` |
| Paired tests (Section VI-A) | `table_paired_point.csv`, `table_paired_point_folds.csv`, `table_paired_interval.csv` |
| Per-fold results | `table_multisite_point.csv`, `table_multisite_intervals.csv`, `table_adaptive_allfolds.csv` |
| Horizon sweep (Section VI-E) | `table_adaptive_horizon.csv` |
| ACI sensitivity (gamma, window) | `table_adaptive_sensitivity.csv` |
| Monthly coverage (Fig. 1b, Section VI-B) | `table_paper_III_monthly.csv` |
| SHAP importance (Fig. 2, Section VI-C) | `table_paper_IV_shap.csv` |
| Stability tests (Section VI-D) | `table_ablation_stability.csv`, row "Full" |
| Clear-sky model check | `table_physical_model_check.csv` |
| Fig. 1-3 | `results/main/figures/` (`fig_intervals_coverage.png`, `fig_shap_beeswarm.png`, `fig_shap_local_clear.png`, `fig_shap_local_cloudy.png`) |
| Adaptive coverage, ablation SHAP figures | `results/revision/figures/` |

All paths in the `table_*` rows are under `results/revision/tables/`.

## Notes
* The physical clear-sky baseline reads the PV plane (tilt, azimuth) from the PVGIS response header. When PVGIS is unreachable it falls back to a 22 degree, south-facing plane, as reported in the paper.
* Second and third sites (Chennai, Almeria) are defined in the revision notebook but were not run for the paper because the PVGIS service was unavailable; they are not part of the reported results.
* Small numerical differences against the published values can occur across library versions (LightGBM, SHAP, pandas).
* Licence: MIT for the code; see `data/README.md` for the data.

## Citation
If you use this repository, please cite the paper (details to be added after publication).
