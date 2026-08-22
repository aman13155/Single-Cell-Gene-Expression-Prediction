# 🧬 Gene Perturbation Prediction Using Deep Learning

## 📌 Project Overview

This project focuses on predicting **gene expression responses after genetic perturbations** using deep learning techniques.

The study uses the **Adamson Perturb-seq dataset** and compares a proposed **Attention-Based Multi-Layer Perceptron (MLP)** model with the **GEARS** framework.

The objective is to predict how the expression levels of thousands of genes change when a specific gene perturbation is introduced.

---

## 🎯 Objectives

* Predict gene expression profiles after genetic perturbation.
* Learn relationships between perturbations and gene expression responses.
* Develop a deep learning model using an MLP and attention mechanism.
* Compare the proposed model with the GEARS baseline.
* Evaluate model performance using regression metrics.
* Analyze actual versus predicted gene expression values.

---

## 🧬 Dataset

The project uses the **Adamson Perturb-seq dataset**.

### Dataset Information

* **Total cells:** Approximately 65,899
* **Genes:** 5,060
* **Control cells:** Approximately 24,263
* **Perturbed cells:** Approximately 41,636
* **Unique perturbations:** Approximately 82

The dataset is represented using the **AnnData** format.

### Input Representation

The model uses:

* Gene expression information
* Perturbation encoding
* Control and perturbed cell information

The final input is transformed into numerical tensors suitable for deep learning.

---

## 🏗️ Proposed Architecture

The proposed approach follows the pipeline:

```text
Adamson Perturb-seq Dataset
            │
            ▼
Data Preprocessing
            │
            ├── Gene Expression Processing
            ├── Perturbation Encoding
            └── Train/Test Split
            │
            ▼
Feature Representation
            │
            ▼
Attention-Based MLP
            │
            ├── Input Layer
            ├── Attention Mechanism
            ├── Dense Layers
            ├── ReLU Activation
            └── Dropout Regularization
            │
            ▼
Predicted Gene Expression
```

---

## 🤖 Models

### 1. Proposed Attention-Based MLP

The proposed model uses:

* Dense neural network layers
* Attention mechanism
* ReLU activation
* Dropout regularization
* Backpropagation
* Adam optimizer

The model learns the relationship between perturbation information and the resulting gene expression profile.

### 2. GEARS

GEARS is used as a baseline model for gene perturbation prediction.

The GEARS model predicts the transcriptomic response of cells after genetic perturbations.

---

## 📊 Evaluation Metrics

The models are evaluated using the following metrics:

### Mean Absolute Error (MAE)

Measures the average absolute difference between actual and predicted expression values.

### Mean Squared Error (MSE)

Measures the average squared prediction error.

### Root Mean Squared Error (RMSE)

Provides the prediction error in the original scale.

### R² Score

Measures how well the predicted values explain the variation in actual gene expression.

### Pearson Correlation

Measures the linear relationship between actual and predicted gene expression values.

---

## 📈 Model Results

The proposed MLP model achieved the following reported test performance:

| Metric              |                          MLP |
| ------------------- | ---------------------------: |
| MAE                 |                       0.1653 |
| RMSE                |                       0.3084 |
| R² Score            |                       0.7480 |
| Pearson Correlation | Calculated during evaluation |

The GEARS model is evaluated using the same metrics for a direct comparison.

| Metric              |  Proposed MLP |         GEARS |
| ------------------- | ------------: | ------------: |
| MAE                 |        0.1653 | To be updated |
| MSE                 | To be updated | To be updated |
| RMSE                |        0.3084 | To be updated |
| R² Score            |        0.7480 | To be updated |
| Pearson Correlation | To be updated | To be updated |

---

## 🔬 Actual vs Predicted Gene Expression

The model predicts expression values for all genes in the test sample.

Example:

| Gene   | Actual Expression | Predicted Expression | Absolute Error |
| ------ | ----------------: | -------------------: | -------------: |
| RPL32  |          5.102628 |             5.185909 |       0.083281 |
| RPS18  |          5.088119 |             5.350200 |       0.262081 |
| RPL13A |          5.065952 |             5.016682 |       0.049270 |
| FTL    |          5.050897 |             4.857112 |       0.193785 |
| RPS8   |          4.762821 |             4.721960 |       0.040861 |
| MALAT1 |          3.903230 |             4.296989 |       0.393759 |
| ACTB   |          3.157191 |             3.430124 |       0.272933 |

---

## 📁 Project Structure

```text
Gene-Perturbation-Prediction/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   ├── data_preprocessing.ipynb
│   ├── mlp_training.ipynb
│   ├── gears_training.ipynb
│   └── evaluation.ipynb
│
├── models/
│   ├── mlp_model.keras
│   └── gears_model/
│
├── results/
│   ├── predictions/
│   ├── actual_vs_predicted/
│   ├── plots/
│   └── metrics/
│
├── src/
│   ├── preprocessing.py
│   ├── model.py
│   ├── train.py
│   └── evaluate.py
│
├── requirements.txt
│
└── README.md
```

---

## ⚙️ Installation

Clone the repository:

```bash
git clone <your-repository-url>
cd Gene-Perturbation-Prediction
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate it.

### Windows

```bash
venv\Scripts\activate
```

### Linux/macOS

```bash
source venv/bin/activate
```

Install the required packages:

```bash
pip install -r requirements.txt
```

---

## 📦 Main Dependencies

```text
Python
TensorFlow
PyTorch
GEARS
PyTorch Geometric
Scanpy
AnnData
NumPy
Pandas
Scikit-learn
SciPy
Matplotlib
```

---

## 🚀 Usage

### Train the MLP Model

```bash
python src/train.py
```

### Evaluate the Model

```bash
python src/evaluate.py
```

### Run GEARS

Initialize the GEARS model using the prepared PertData object:

```python
from gears import GEARS

model = GEARS(
    pert_data,
    device="cuda"
)

model.model_initialize(
    hidden_size=64
)
```

---

## 📊 Pearson Correlation Calculation

```python
from scipy.stats import pearsonr

y_true = Y_test.flatten()
y_pred = pred_test.flatten()

pearson_corr, p_value = pearsonr(
    y_true,
    y_pred
)

print("Pearson Correlation:", pearson_corr)
```

---

## 🔮 Future Work

* Evaluate on additional Perturb-seq datasets such as Norman.
* Investigate unseen perturbation prediction.
* Integrate biological knowledge embeddings.
* Explore GenePT and protein interaction features.
* Experiment with Graph Neural Networks and Transformer architectures.
* Improve model interpretability.
* Develop methods for cross-dataset generalization.

---

## 🛠️ Technologies Used

* **Python**
* **TensorFlow / Keras**
* **PyTorch**
* **GEARS**
* **PyTorch Geometric**
* **Scanpy**
* **AnnData**
* **Scikit-learn**
* **NumPy**
* **Pandas**
* **Matplotlib**

---

## 👨‍💻 Author

**Aman **

MCA Student
University of Mysore

---

## 📄 License

This project is intended for **academic and research purposes**.
