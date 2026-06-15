# TRACE: Trust-Region Actions with Conformal Evidence for Network Intrusion Detection

This repository contains the official implementation of **TRACE**, a novel framework that bridges the gap between raw explainable AI (XAI) outputs and actionable, automated incident response in Network Intrusion Detection Systems (NIDS).

## Overview

Modern Machine Learning (ML) based NIDS achieve high detection accuracy but suffer from a critical operational bottleneck: the inability to map complex threat scores and high-dimensional XAI explanations into safe, automated mitigation actions. **TRACE** introduces a contract-based mitigation framework powered by Conformal Prediction to rigorously quantify XAI uncertainty and map it to automated defensive actions (e.g., block, throttle, defer to analyst) while satisfying strict utility constraints.

### Key Contributions
* **Conformal Action Sets:** Adapts conformal risk control to generate mathematically valid sets of defensive actions.
* **XAI-Driven Threat Contracts:** Implements a contract system where mitigation actions are bounded by the uncertainty and logical limits of local explanations (SHAP/LIME).
* **Automated Decision Engine:** Operates under a minimax utility framework to confidently automate high-severity actions when XAI confidence is high, and safely defer to analysts under high uncertainty.

## Code Structure

The implementation is structured as a pipeline of sequential Jupyter Notebooks, ensuring complete reproducibility from raw data to final evaluation:

1. `00_download_datasets.ipynb`: Scripts to retrieve public network intrusion datasets.
2. `01_data_preprocessing.ipynb`: Pipeline for data cleaning, split-before-fit preprocessing, and feature engineering to prevent data leakage.
3. `02_detector_training.ipynb`: Training and tuning of state-of-the-art tree-based ML classifiers (XGBoost, LightGBM, CatBoost) for baseline intrusion detection.
4. `03_xai_baselines.ipynb`: Computation of local post-hoc explanations (SHAP and LIME) for intrusion alerts.
5. `04_trace_core_method.ipynb`: The core implementation of the TRACE framework, including conformal risk thresholds and mitigation action mappings.
6. `05_ablation_studies.ipynb`: Extensive ablation studies validating individual components of the TRACE pipeline.
7. `06_results_evaluation.ipynb`: Aggregation of results, metrics, and visualization scripts used for evaluation.
8. `07_sota_baseline_comparison.ipynb`: Direct comparison with recent state-of-the-art adaptive and explanation-guided intrusion response systems.
9. `08_adaptive_attacker_evasion.ipynb`: Stress tests simulating adaptive attackers attempting to evade the conformal thresholds.
10. `09_utility_matrix_sensitivity.ipynb`: Sensitivity analyses on varying organizational risk tolerances and utility matrices.

## Datasets

This study evaluates the framework across four diverse, public NIDS benchmarks. Due to size constraints, datasets are not included directly in this repository. They can be obtained from their respective public repositories:

* **UNSW-NB15:** [https://research.unsw.edu.au/projects/unsw-nb15-dataset](https://research.unsw.edu.au/projects/unsw-nb15-dataset)
* **CSE-CIC-IDS2018:** [https://www.unb.ca/cic/datasets/ids-2018.html](https://www.unb.ca/cic/datasets/ids-2018.html)
* **CICIoT2023:** [https://www.unb.ca/cic/datasets/iotdataset-2023.html](https://www.unb.ca/cic/datasets/iotdataset-2023.html)
* **Edge-IIoTset:** [https://www.kaggle.com/datasets/siddharthm1698/edge-iiotset-cyber-security-dataset-of-iot-iiot](https://www.kaggle.com/datasets/siddharthm1698/edge-iiotset-cyber-security-dataset-of-iot-iiot)

To reproduce the experiments, use the `00_download_datasets.ipynb` notebook, which will configure the required dataset directories and fetch open files automatically.

## Requirements

* Python 3.9+
* `numpy`, `pandas`, `scikit-learn`, `scipy`
* `xgboost`, `lightgbm`, `catboost`
* `shap`, `lime`
* `matplotlib`, `seaborn`

To install the core requirements:
```bash
pip install -r requirements.txt
```

*(Note: Ensure you are running the notebooks in an environment with sufficient memory, particularly for SHAP value computation over the CSE-CIC-IDS2018 dataset.)*

## Usage

1. Clone this repository.
2. Download the datasets using Notebook `00` or manually place them in the adjacent `DATASETS/` directory.
3. Run the notebooks sequentially (from `01` to `09`) to fully reproduce the pipeline and analytical findings.
