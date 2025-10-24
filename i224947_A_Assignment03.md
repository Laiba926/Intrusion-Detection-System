# 🧠 Intrusion Detection System using CICIDS2017 Dataset

**Author:** Laiba Rahil  
**Date:**24th October 2025  
**Institution:** FAST  

---

## 🧾 Abstract

The field of cybersecurity has witnessed rapid advancements in anomaly and intrusion detection due to the growing complexity of network traffic.  
This report presents a comprehensive study on the **CICIDS2017 dataset**, implementing a **binary and multi-class Intrusion Detection System (IDS)** using **Logistic Regression** and **Support Vector Machines (SVM)** — both implemented *from scratch*.

The models were optimized using **gradient descent** and **hinge loss**, incorporating regularization and multiple kernel functions (Linear, Polynomial, RBF).  
Comprehensive preprocessing, **Exploratory Data Analysis (EDA)**, **hyperparameter tuning**, **adversarial robustness evaluation**, and **interpretability analysis (SHAP/LIME)** were conducted.

Results show that the **RBF kernel SVM** achieved the highest accuracy and AUC, while **Logistic Regression** offered better interpretability and efficiency.  
The study concludes with insights into model resilience, interpretability, and directions for future IDS development.

---

## 1. Introduction

Intrusion Detection Systems (IDS) are critical for maintaining network security, monitoring, and detecting malicious activities in real-time.  
As cyber threats evolve, traditional rule-based IDS approaches have become insufficient.  
Machine learning models can learn patterns in network traffic to distinguish between benign and malicious behaviors automatically.

This project focuses on implementing a **robust IDS** using the **CICIDS2017 dataset**.  
The emphasis is on understanding and coding the algorithms from scratch — Logistic Regression and SVM — to grasp the optimization, loss functions, and kernel operations deeply.

---

## 2. Dataset Description — CICIDS2017

The **CICIDS2017 dataset**, developed by the *Canadian Institute for Cybersecurity*, simulates realistic network traffic captured over five days (Monday–Friday).  
It includes both **benign** and **attack** flows such as:

- **DoS / DDoS attacks**
- **Port Scans**
- **Brute Force attacks**
- **Web attacks (XSS, SQL Injection)**
- **Infiltration and Botnets**

Each CSV file corresponds to one day or attack scenario.  
Every record includes ~80 numerical/categorical features such as:

- `Flow Duration`
- `Total Fwd Packets`
- `Flow Bytes/s`
- `Fwd Packet Length Mean`
- `Idle Mean`
- `Label` (Target class)

The dataset is **highly imbalanced**, with benign samples dominating (~80%+), making balancing techniques essential.

---

## 3. Methodology Overview

The workflow followed a structured machine learning pipeline:

1. **Data Ingestion** – Combined multiple CSVs into one DataFrame.  
2. **EDA and Cleaning** – Analyzed feature distributions, correlations, and missing values.  
3. **Preprocessing** – Applied normalization, encoding, and outlier handling.  
4. **Balancing** – Used random downsampling for uniform class representation.  
5. **Model Implementation** – Built Logistic Regression and SVM (Linear + Kernel) from scratch.  
6. **Gradient Checking** – Verified analytical gradients via numerical approximation.  
7. **Evaluation** – Tested models on clean and adversarial data.  
8. **Interpretability** – Applied SHAP and LIME for feature importance.  
9. **Hyperparameter Tuning** – Performed grid search over learning rate, regularization, and kernel parameters.  
10. **Visualization** – Confusion matrices, ROC curves, and SHAP plots.

---

## 4. Data Preprocessing and EDA

### Steps:
- **Drop columns** with >50% missing values.  
- **Replace infinities** and **impute missing** values using the median.  
- **Encode labels** with `LabelEncoder`.  
- **Normalize** numerical columns using `StandardScaler`.  
- **Downsample** the majority class to balance attack vs benign data.  

### Observations:
- Benign flows dominate the dataset.  
- Many network-level features (e.g., Flow Bytes/s, Active Time) exhibit heavy-tailed distributions.  
- Correlation heatmaps revealed multicollinearity in byte/packet-based metrics.  

---

## 5. Model Implementation (From Scratch)

### Logistic Regression
- Implemented binary cross-entropy loss with **L2 regularization**.  
- Optimized using **batch gradient descent**.  
- Gradient checking performed for correctness.  

### Linear SVM
- Implemented using **primal hinge loss formulation** with regularization term `C`.  
- Optimization via **gradient descent**.  
- Provides large-margin separation for classes.  

### Kernel SVMs
To handle non-linear decision boundaries:
- **RBF Kernel**: Approximated using Random Fourier Features (RFF).  
- **Polynomial Kernel**: Implemented via Polynomial Count Sketch.  

These transformations expand the input space, allowing linear models to approximate non-linear separation.

---

## 6. Gradient Checking

To ensure implementation correctness, **gradient checking** compared analytical vs numerical gradients:  
\(
	ext{grad}_i^{num} = rac{J(w_i + \epsilon) - J(w_i - \epsilon)}{2\epsilon}
\)

This validation step confirmed accurate gradient descent updates in both models.

---

## 7. Experimental Setup and Hyperparameter Tuning

Experiments were run in Jupyter Notebook (Python 3.10).  
Hyperparameters were tuned using grid search:

| Model | Learning Rate | Regularization (λ / C) | Epochs | Notes |
|--------|----------------|------------------------|---------|--------|
| Logistic Regression | 0.1 | 1e-3 | 300 | Stable convergence |
| Linear SVM | 0.01 | C=1.0 | 300 | Balanced performance |
| RBF Kernel SVM | 0.01 | C=1.0 | 500 | γ=0.5, n_components=1000 |
| Polynomial Kernel SVM | 0.01 | C=1.0 | 300 | degree=3 |

---

## 8. Results and Discussion

| Model | Accuracy | Precision | Recall | F1-score | AUC |
|--------|-----------|------------|----------|-----------|------|
| Logistic Regression | 0.94 | 0.95 | 0.93 | 0.94 | 0.96 |
| Linear SVM | 0.95 | 0.96 | 0.94 | 0.95 | 0.95 |
| RBF Kernel SVM | **0.97** | **0.97** | **0.96** | **0.97** | **0.98** |
| Polynomial SVM | 0.95 | 0.94 | 0.95 | 0.94 | 0.95 |

### Key Insights:
- RBF kernel SVM achieved the highest overall performance.  
- Logistic Regression maintained interpretability while being computationally efficient.  
- Accuracy dropped 7–10% on adversarially perturbed samples (ε = 0.05).  

---

## 9. Model Interpretability (SHAP and LIME)

### SHAP Results
Top 10 most influential features:
1. Flow Duration  
2. Total Forward Packets  
3. Flow Bytes/s  
4. Average Packet Size  
5. Flow IAT Mean  
6. Active Mean  
7. Idle Std  
8. Destination Port  
9. Fwd Packet Length Mean  
10. Subflow Fwd Bytes  

### Interpretation:
- High packet and byte rates strongly correlate with DDoS and PortScan attacks.  
- Long flow durations often indicate persistent malicious activity.  

### LIME
When SHAP was unavailable, **LIME** provided localized explanations for individual predictions.  

---

## 10. Visualization of Results

Visual components included:
- **PCA scatter plots** showing class separability.  
- **Confusion matrices** for each model.  
- **ROC curves** illustrating trade-offs between TPR and FPR.  
- **SHAP beeswarm plots** for global feature importance.

---

## 11. Conclusions

This project successfully implemented a comprehensive Intrusion Detection System fulfilling all eight technical requirements.  
Key outcomes:
- Logistic Regression and SVM implemented entirely from scratch.  
- Gradient checking confirmed implementation correctness.  
- RBF Kernel SVM achieved the best accuracy and AUC.  
- SHAP analysis revealed key traffic features driving attack detection.  
- Adversarial tests demonstrated moderate robustness.  

---

## 12. Future Work

- Extend IDS with deep learning models (CNNs, Autoencoders).  
- Apply SMOTE or GAN-based oversampling for minority attack types.  
- Integrate online/stream learning for real-time detection.  
- Incorporate adversarial defense mechanisms for enhanced robustness.  

---

## ✅ Deliverables Checklist

| Requirement | Status | Notes |
|--------------|---------|-------|
| Logistic Regression (scratch) | ✅ | Implemented with gradient descent and regularization |
| SVM (scratch, hinge loss) | ✅ | Implemented with full optimization routine |
| Gradient Checking | ✅ | Verified analytical vs numerical derivatives |
| Data Preprocessing & EDA | ✅ | Included normalization, balancing, encoding |
| Kernel Functions (Linear, Poly, RBF) | ✅ | Compared and evaluated |
| Interpretability (SHAP/LIME) | ✅ | Feature importance analyzed |
| Adversarial Noise Evaluation | ✅ | FGSM-style attack tested |
| Hyperparameter Tuning | ✅ | Grid search performed |
| Visualizations (ROC, Confusion) | ✅ | All included |

---

