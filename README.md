Comparative Study of Ensemble Models on NSL-KDD
=================================================

**Project Overview**
- **Summary:**: Comparative experiments that explore ensemble and single-model approaches on the NSL-KDD intrusion detection dataset. The repository contains Jupyter notebooks that perform data reading and preprocessing, train Random Forests, combined ensembles (Random Forest + Logistic Regression + KNN), SVM/XGBoost/LightGBM experiments, and an LSTM-based model.

**Repository Structure**
- **Notebooks:**: [01_data reading and preprocessing.ipynb](01_data%20reading%20and%20preprocessing.ipynb), [02_Ensemble1_Random Forest.ipynb](02_Ensemble1_Random%20Forest.ipynb), [03_Ensemble2_Random Forest_Logistic Regression_K Neighbors.ipynb](03_Ensemble2_Random%20Forest_Logistic%20Regression_K%20Neighbors.ipynb), [04_Ensemble3_SVM_XGboost_LightGBM.ipynb](04_Ensemble3_SVM_XGboost_LightGBM.ipynb), [05_Ensemble4_lstm.ipynb](05_Ensemble4_lstm.ipynb)
- **Data:**: data/ (contains NSL-KDD related files such as [data/KDDTrain+.arff](data/KDDTrain+.arff), [data/KDDTest+.arff](data/KDDTest+.arff), and text variants)

**Notebooks — Short descriptions**
- **01_data reading and preprocessing.ipynb**: Loads the NSL-KDD ARFF/TXT files, performs feature parsing, label encoding, scaling, feature selection and creates train/test splits used by the subsequent notebooks.
- **02_Ensemble1_Random Forest.ipynb**: Trains and evaluates Random Forest baselines, includes cross-validation and performance metrics (accuracy, precision, recall, F1, confusion matrix).
- **03_Ensemble2_Random Forest_Logistic Regression_K Neighbors.ipynb**: Implements stacked or combined ensembles using Random Forest, Logistic Regression, and K-Nearest Neighbors; compares ensemble strategies and voting/stacking results.
- **04_Ensemble3_SVM_XGboost_LightGBM.ipynb**: Compares SVM, XGBoost, and LightGBM models; includes hyperparameter tuning and feature importance analysis for tree-based models.
- **05_Ensemble4_lstm.ipynb**: Implements LSTM-based model for sequence modeling on preprocessed NSL-KDD data where applicable. Useful to test deep-learning-based approaches; can use CPU but benefits from GPU for training speed.

**Data Files**
- **Included files:**: The `data/` directory includes multiple ARFF and TXT dataset files commonly used for the NSL-KDD experiments: `KDDTrain+.arff`, `KDDTrain+.txt`, `KDDTrain+_20Percent.*`, `KDDTest+.arff`, `KDDTest-21.*`. Use the preprocessing notebook to load and inspect.

**Setup & Installation**
- **Python version recommendation:**: Python 3.8–3.11
- **Install dependencies:**: Create a virtual environment and install requirements.

```bash
# create and activate virtualenv (example using venv)
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

- **Jupyter:**: Open notebooks with Jupyter Lab or Jupyter Notebook.

**Running the notebooks**
- **1 — Preprocess data first:** Open and run [01_data reading and preprocessing.ipynb](01_data%20reading%20and%20preprocessing.ipynb) start-to-finish to prepare the datasets for the models.
- **2 — Run model notebooks:** Run the other notebooks in order (02 → 03 → 04 → 05) to reproduce experiments. Each notebook contains cells for training, evaluation and saving intermediate artifacts.

**Reproducing results**
- **Random seeds:**: For reproducible results check notebook cells that set `random_state` for scikit-learn models and NumPy/TensorFlow seeds where applicable.
- **Hardware recommendations:**: Tree-based models and scikit-learn experiments run well on CPU. The LSTM notebook benefits from a GPU and a recent `tensorflow` installation but will run on CPU as well (slower).

**Notes & Tips**
- **ARFF reading:**: The notebooks assume the ability to read ARFF files. If ARFF reading fails, ensure `liac-arff` or `scipy` is installed and the data path is correct.
- **Large training times:**: XGBoost/LightGBM and LSTM model training times may be significant depending on CPU/GPU. Use smaller subsets (e.g., `KDDTrain+_20Percent`) while iterating.
- **Memory:**: If you hit memory problems, reduce batch sizes in the LSTM notebook or use the 20% training subset.

**Files added by this change**
- **README:**: This file — README.md
- **Requirements:**: requirements.txt

**Contact / Next steps**
- If you want, I can (choose one):
  - run a dependency check and pin exact versions from your environment,
  - convert notebooks to Python scripts for batch runs,
  - add a small example script that runs preprocessing + one model end-to-end.

Thank you — tell me which follow-up you'd like next.
