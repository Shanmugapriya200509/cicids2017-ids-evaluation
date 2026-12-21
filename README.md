# CICIDS2017 Intrusion Detection System Evaluation

This repository contains the code and experimental results for an intrusion detection system using the CICIDS2017 dataset.

## Models
- Random Forest
- XGBoost
- Bi-LSTM

## Dataset
CICIDS2017

## Notebook
`FinalAdvanced_Intrusion_Detection_CICIDS2017.ipynb`

## Environment
Python and machine learning library versions will be documented after verification against the environment used for the reported experiments.

## Files used for the tables in the paper

The result files below are also in the folder `results_final/`.

| Paper content | File |
|---|---|
| Table II: cleaning steps and row counts | `pipeline_log (1).csv` |
| Table VI: Random Forest and XGBoost, ten seeds (42-51) | `results_rf_xgb.csv` |
| Table VI: Bi-LSTM | `results_bilstm.csv` holds the repeat run (all ten runs used 15 epochs). The first run reported in Table VI was printed in the notebook output and is not saved as a separate file. |
| Table VIII: effect of duplicate flows | `results_withdup_original_file.csv` (with duplicates); `results_rf_xgb.csv` (deduplicated) |
| Tables IX and XIV: class-capping ablation | `ablation_results_table_IX.csv` (per seed), `ablation_summary_mean_sd.csv` (mean and SD) |
| Table XI: paired XGBoost minus Random Forest differences | `paired_differences_xgb_minus_rf.csv` |
| Table XII: MLP baseline | `results_mlp.csv` |
| Table XIII: per-class results over ten splits | `perclass_10seeds_RF_XGB.csv`, `perclass_summary_mean_sd.csv` |
| SHAP stability across seeds | `shap_stability_per_seed.csv`, `shap_stability_summary.csv` |
| SHAP on the reduced feature set (61 features) | `shap_reduced_per_seed.csv` (per seed), `shap_reduced_vs_full.csv` (comparison with the 78-feature run) |
| Hyperparameter sensitivity check (seed 42) | `xgb_tuning_val.csv` and `rf_tuning_val.csv` (validation search), `tuning_test_seed42.csv` (default vs tuned, tested once on the seed-42 test split) |
| Reduced-feature runs (redundant columns removed) | `results_reduced.csv` |
| Code | `FinalAdvanced_Intrusion_Detection_CICIDS2017_final.ipynb` |

Files uploaded earlier (`ablation_results.csv`, `results_withdup.csv`, `class_count.csv`, `classwise_seed42_*.csv`, `shap_per_attack.csv`, `shape_summary.csv`, the older notebook) come from an earlier version of the analysis and have not been re-checked against the final paper. `ablation_results.csv` is superseded by `ablation_results_table_IX.csv`.

Input file: `combinenew.csv`, 872,409,302 bytes, MD5 `7dc8be623c2827a6110adf7c5ec86936`. The source page of this file was not recorded. Verify the MD5 after any transfer.
