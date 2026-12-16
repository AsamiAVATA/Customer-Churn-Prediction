# ⚡ Deep Learning Customer Churn Prediction

<p align="left">
  <img src="https://img.shields.io/badge/Python-3.8%2B-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/TensorFlow-2.x-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white" />
  <img src="https://img.shields.io/badge/Keras-Deep%20Learning-D00000?style=for-the-badge&logo=keras&logoColor=white" />
  <img src="https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white" />
</p>

A neural network that predicts whether a bank customer will leave (churn).

## Data
[Credit Card Customer Churn](https://www.kaggle.com/datasets/rjmanoj/credit-card-customer-churn-prediction) (`Churn_Modelling.csv`): 10,000 customers, 2,037 of whom churned (about 20%).

Preprocessing: dropped `RowNumber`, `CustomerId` and `Surname`; one-hot encoded `Gender` and `Geography`; 80/20 train/test split; `StandardScaler` on the features.

## Model
Keras `Sequential`: `Dense 11 (ReLU) → Dense 6 (ReLU) → Dense 1 (sigmoid)`, binary cross-entropy, Adam, 40 epochs with a 20% validation split.

## Results
| Metric | Value |
|---|---|
| Test accuracy (2,000 customers) | **86.2%** |
| Final validation accuracy | 85.4% |

## How to run
```bash
pip install tensorflow scikit-learn pandas matplotlib
jupyter notebook first-neural-network-customer-churn-prediction.ipynb
```
Download the dataset from Kaggle and update the CSV path in the notebook.

## 📁 Repository Structure
```text
Customer-Churn-Prediction/
├── ⚙️ first-neural-network-customer-churn-prediction.ipynb   # Neural network implementation notebook
└── 📄 README.md                                            # Project documentation
```
