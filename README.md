# The Variance of Cross-Validation in the Proportional Regime: Exact Laws and Critical Learners

Code and stored results for the paper by Emmanuel Pintelas. Code licence: MIT (see `LICENSE`). The data sets are not
redistributed and keep their own licences.

## Contents

| folder | what it holds |
|---|---|
| `ridge_law/` | simulations of the ridge law and of its coverage: `tests/` (first check scripts), `tests_EX1/` (systematic synthetic study, `results_all.csv`), `tests_TH3/` (variance estimators), `tests_DP1/`, `tests_DP2/`, `checks/` (numerical checks of the ridge theorem and of the normal limit), `theory_tables.py` (closed-form tables) |
| `smooth_and_nonsmooth/` | `tests/` (exact least-absolute-deviations solver `lad_tools.py`, leave-one-out and K-curve runs in `lad_runs/`), `br3/` (limit equations used by several scripts), `EXA/` (solvers, simulation, analysis, `results.json`), `tests_DP3/`, `tests_DP4/`, `tests_DP7/`, `checks/` (numerical checks of the smooth and non-smooth theorems) |
| `real_data/` | registered studies `EXC/` (first) and `EXD/` (second); exploratory round `tests_EX2/`, rerun `tests_V2/` (also has synthetic checks), `tests_INT1/i2_table.csv`; `download_data.py` |
| `model_comparison/` | comparison of two models (`tests_TH5/`) |
| `figures/` | figure scripts, their inputs in `data/`; output goes to `figures/output/` |

This file describes the complete folder (about 20 MB, 10 MB compressed). It will be released at
https://github.com/EmmanuelPintelas/cv-variance.

If the folder you are reading is named `code_light`, it is the light version made for uploads with a size limit. It holds the scripts,
this file, the two registration files with their hashes, and the logs and result files of at most 100 kB each. Stored results above
100 kB and all `.npz` files are left out. In particular the inputs `EX1_results_all.csv`, `EXC_settings.csv` and `EXD_settings2.csv`
of four figure scripts are missing there, so `fig_ridge_law.py`, `fig_ridge_coverage.py`, `fig_real_variance.py`,
`fig_real_coverage.py` and any script that reads an `.npz` file need the complete folder.

The folder names are the working names of the studies. The logs are the original output, except that local paths were shortened and
working labels were reworded; comments were edited in the same way, and relative paths in a few check scripts were corrected. No number was changed. Comments and folder names cite the working proofs by number:
DP1 is the ridge law (Appendix B), DP2 the normal limit and coverage (Appendix C), DP3 the smooth losses (Appendix D), DP4 and DP7 the critical
learners (Appendix E). Their internal section and statement numbers differ from those of Online Appendix 1, and the working texts are not included.

## Environment

Python 3.13 (3.13.5 used). Versions on the machine that produced the results:

    numpy==2.3.5
    scipy==1.16.3
    scikit-learn==1.8.0
    matplotlib==3.10.8
    pandas==3.0.0
    joblib==1.5.3
    threadpoolctl==3.6.0
    numba==0.68.0       (smooth_and_nonsmooth: EXA, checks/DP4_scripts)
    torch==2.7.1        (CUDA 11.8 build; real_data, synthetic check of EXD, ridge_law/checks/DP2_scripts/num2_*.py)
    pyarrow==26.0.1     (real_data, reading the parquet files)
    sympy==1.14.0       (ridge_law/checks/DP2_scripts/r2_checks.py)

Hardware: a laptop with an Intel Core i7-11800H, 34 GB of memory and an RTX 3070 Laptop GPU, shared with other jobs.

Random seeds are fixed in the scripts (or given as a command-line argument). Run every script from inside its own folder.
Many scripts write their results next to themselves and skip files that exist; run them in a copy of the archive if the
stored results are to be kept. Parallel BLAS threads are best switched off (`OMP_NUM_THREADS=1`).

## Figures

    cd figures
    python fig_ridge_law.py        # and so on; each takes seconds

| figure of the paper / Online Appendix 2 | script (`figures/`) | stored input (`figures/data/`) |
|---|---|---|
| ridge law (paper) | `fig_ridge_law.py` | `EX1_results_all.csv` |
| growth for least absolute deviations (paper) | `fig_lad_growth.py` | `lad_Kcurve_log.txt`, `lad_fast_log.txt`, `EXA_results.json` |
| quantile regression at leave-one-out (paper) | `fig_blind_test.py` | `EXA_results.json`, `blind_test_table.md` |
| variance ratio on real data (paper) | `fig_real_variance.py` | `EXC_settings.csv`, `EXD_settings2.csv` |
| coverage, ridge (Appendix 2) | `fig_ridge_coverage.py` | `EX1_results_all.csv` |
| Huber loss towards LAD (Appendix 2) | `fig_huber_to_lad.py` | `EXA_results.json` |
| coverage on real data (Appendix 2) | `fig_real_coverage.py` | `EXC_settings.csv`, `EXD_settings2.csv` |
| two models (Appendix 2) | `fig_two_models.py` | `t3_A.json`, `t3_B.json`, `t3_C.json` |

## Tables

`R` = `ridge_law`, `S` = `smooth_and_nonsmooth`, `D` = `real_data`.

| table (LaTeX label) | script | stored result |
|---|---|---|
| sharp bound (`tab:a-sharp-bound`) | `R/theory_tables.py` | closed form |
| ridge inflation factor (`tab:ridge-rho`) | `R/theory_tables.py` | closed form |
| limits of the ratio (`tab:critical-values`), and the sample sizes listed in the text after it | `R/theory_tables.py` | closed form |
| criteria, main text (`tab:criteria`) | `D/EXC/analyze.py`, `D/EXD/analyze2.py` | `D/EXC/criteria.json`, `D/EXD/criteria2.json` |
| losses (`tab:e-losses`) | none (analytic statements) | |
| coverage for ridge (`tab:inf-coverage`) | `R/checks/DP2_scripts/num2_mc.py`, `num2_an.py`, `num2_tab.py` | `num2_an_log.txt`, `num2_tables.md` |
| synthetic ridge variants and threshold (`tab:app-ridge-variants`, `tab:app-ridge-threshold`) | `R/tests_EX1/ex1_run.py`, `ex1_analyse.py`, `ex1_tables.py` | `results_all.csv`, `tables_auto.md` |
| the four failures of the law, fourth item in the text | `R/checks/DP1_scripts/`; setting with two-point entries: `R/checks/DP1v2_scripts/t1_bounded_df.py` (arguments `decay two` and the seconds per cell) | `comp_results.jsonl`, `comp800.txt`; `DP1v2_scripts/t1_decay_two.txt` |
| intervals on synthetic data (`tab:app-intervals`) | `D/tests_V2/v2_nested.py`, `v2_sim.py` | `v2_nested_0.1.txt`, `v2_nested_0.01.txt`, `v2_sim_log.txt` |
| smooth losses (`tab:app-smooth`); Huber at fixed K | `S/tests_DP3/t2_cv.py`; `S/tests/lead_check_cv_mestimator.py` | `t2_cv_*_log.txt`; `lead_check_cv_mestimator_log.txt` |
| LAD, direct simulation (`tab:app-lad`) | `S/tests/lead_check_cv_lad_fast.py`, `lad_merge.py`; `S/EXA/sim.py` | `lead_check_cv_lad_Kcurve_log.txt`, `lad_runs/`; `EXA/tables.md` |
| LAD, cross term alone (`tab:app-ustat`) | `S/tests_DP4/dp4_ustat.py`, `dp4_ustat2.py`, `dp4_tables.py` | `runs/`, `tables_log.txt` |
| quantile regression, many folds (`tab:app-quantile`) | `S/EXA/sim.py`, `analyze.py`; limit formula and factor: `S/checks/DP4_scripts/num_theory.py`, `num_chif.py` | `EXA/results.json`, `tables.md`, `figures/data/blind_test_table.md` (see the note below) |
| second program for the factor (`tab:app-chi`) | `S/checks/DP4_scripts/num_ustat.py`, `num_analyze.py` | `num_analyze_output.txt` |
| measured trace (text of Appendix 2) | `S/tests_DP4/dp4_classes.py` | `classes_log.txt` |
| LAD coverage (`tab:app-lad-coverage`) | `S/EXA/analyze.py` | `EXA/results.json`, `tables.md` |
| data sets (`tab:app-data`) | `D/EXC/prep.py`, `screen.py`; `D/EXD/prep2.py`, `screen2.py` | `EXC/screen.json`, `EXD/screen_pilot.json` |
| synthetic check before the second study (`tab:app-phase0`) | `D/EXD/phase0.py`, `phase0_report.py` | `EXD/logs/phase0_table.md` |
| all criteria, main results, results by data set (`tab:app-criteria`, `tab:app-real-main`, `tab:app-real-datasets`) | `D/EXC/analyze.py`, `posthoc*.py`; `D/EXD/analyze2.py` | `settings.csv`, `tables.md`, `criteria.json`; `settings2.csv`, `phase2_tables.md`, `criteria2.json` |
| two models (`tab:app-two`) | `model_comparison/tests_TH5/t3_estimator_check.py` | `t3_A.json`, `t3_B.json`, `t3_C.json` and logs |

**Note on the limit formula for least absolute deviations and quantile regression at K = n.** `EXA/results.json`, `EXA/tables.md` and
(at n = 800) `figures/data/blind_test_table.md` keep limits that were computed on a coarse grid (step 0.004, `br3/`). Their error reaches 7e-4 at
n = 400 and 6e-3 at n = 800. The paper prints values from a quadrature without this error, which `num_theory.py` reproduces. For
the quantile loss they are 5.2328 (level 0.25) and 4.8984 (level 0.1) at n = 400, where the stored values are 5.2335 and 4.8990, and 6.4195 and
5.9695 at n = 800, where they are 6.4205 and 5.9674. For the absolute loss at n = 800 the value is 7.7204 (stored: 7.7140). The simulated values are not affected.
The coverages at n = 800 in `tab:app-lad-coverage` were computed with the stored coarse-grid value rho = 2.238; the table prints the corrected 2.239.

**Note on set B of the second study.** `EXD/analyze2.py` selects the settings with naive coverage below 0.92. Through floating-point
rounding it also counts eight settings (six for the squared loss, two for the absolute loss) with coverage exactly 0.92. The paper
says so in Online Appendix 2; no verdict changes.

## Rerunning the studies

Times are those of the logs, on the shared laptop; "process time" is summed over parallel processes.

| study | commands (from inside the folder) | time |
|---|---|---|
| ridge study EX1 | `python ex1_run.py 8` (8 processes), `ex1_analyse.py`, `ex1_tables.py` | about 17 hours of process time |
| LAD leave-one-out and K curve | `python lead_check_cv_lad_fast.py n p K reps seed` (K = 0: leave-one-out), then `lad_merge.py` | minutes to hours per cell |
| EXA | `python sim.py`, `sim_extra.py`, `sim_extra2.py`, `analyze.py` | main batch 88 minutes |
| smooth checks (DP3) | `python t2_cv.py A` (and the other group letters) | seconds to about 25 minutes per setting |
| cross-term estimates (DP4) | `dp4_ustat2.py`; `checks/DP4_scripts/jobs1.sh` to `jobs4.sh` | up to about 15 minutes per run |
| two models | `python t3_estimator_check.py` | not recorded |
| first registered study | `download_data.py`; `EXC/prep.py`, `screen.py`, `run.py <datasets> <n> <cpu or cuda> 400`, `nested.py`, `analyze.py` | about 7 hours of process time |
| second registered study | `EXD/phase0.py <cell> <reps>`; `prep2.py`, `screen2.py`, `run2.py <cpu or cuda> 200,500,1000`, `analyze2.py` | about 7 hours of process time, about 1.7 hours of wall time |

Commands show the entry points; the arguments are given in the first lines of each script.

## Data

All registered data sets are public on OpenML (`https://www.openml.org/d/<id>`).

- First study: 44027, 44964, 574, 44976, 42903, 42225, 44961.
- Second study: 44992, 42724, 44974, 44975, 42571, 44143, 4549, 45034.

`python real_data/download_data.py` fetches the parquet files through the OpenML API into `EXC/data/` and `EXD/data/`
(`prep.py` and `prep2.py` expect them there). The downloaded and prepared files take about 0.8 GB (first study) and 0.9 GB (second).
The files `ds_*.pq` are not part of the archive.

The exploratory round uses California housing, covertype (`sklearn.datasets.fetch_covtype`), MNIST (IDX files in
`~/.cache/mnist_idx/`) and DINOv2 features of CIFAR-10. It reads them below the folder given by the environment variable
`CV_DATA_ROOT` (default: the home folder): `ex1_data/cal.npz` (arrays `X`, `y`), `ex2_data/`, and
`datasets/feats/cifar10_dinov2.pt` (tensors `ftr`, `fte`, `ytr`, `yte`). The two prepared inputs (the California array and
the CIFAR-10 features) are not included and no script here builds them.

## Files left out, and how to regenerate them

| left out | size | regenerated by |
|---|---|---|
| per-resample records of the first study, `EXC/raw/` | about 70 MB | `EXC/run.py`, `nested.py` |
| per-resample records of the second study, `EXD/raw/` (including the synthetic check) | about 145 MB | `EXD/run2.py`, `phase0.py` |
| per-replication results of EX1, `tests_EX1/results/` | about 200 MB | `ex1_run.py` |
| replications of EXA, `EXA/runs/` and `EXA/raw/` | about 70 MB | `sim*.py`, `analyze.py` |
| per-resample records of the exploratory round (`res_*.json`, `v2_real_*.npz`) | about 22 MB | `run_ex2.py`, `run_syn.py`, `v2_real.py` |
| raw draws of the coverage check (DP2) | about 110 MB | `checks/DP2_scripts/num2_driver*.py`, `t3_mc.py` |
| runs of the second cross-term program (DP4) | about 16 MB | `checks/DP4_scripts/jobs1.sh` to `jobs4.sh` |

Scripts that read these files (for example `EXC/analyze.py`, `EXD/analyze2.py`, `EXA/analyze.py`) need them regenerated first;
the per-setting tables they produced are included.

## Registrations

`real_data/EXC/PREREGISTRATION.md` and `real_data/EXD/PREREGISTRATION_2.md` are included unchanged with their `.sha256`
files (`sha256sum PREREGISTRATION.md`).
