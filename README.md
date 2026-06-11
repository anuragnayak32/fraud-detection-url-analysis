# 🛡️ Phishing Attack Detection using Transformer, Graph Neural Network, and Metadata-Based Learning

![Python](https://img.shields.io/badge/Python-3.x-blue)
![PyTorch](https://img.shields.io/badge/PyTorch-DeepLearning-red)
![GNN](https://img.shields.io/badge/Graph-NeuralNetwork-green)
![Transformer](https://img.shields.io/badge/Transformer-Attention-orange)
![Status](https://img.shields.io/badge/Project-Completed-success)

## 📌 Overview

Phishing attacks are one of the most common cybersecurity threats, where attackers create malicious URLs that imitate legitimate websites to steal sensitive user information such as passwords, banking credentials, and personal data.

This project proposes a hybrid deep learning framework that combines:

* Character-Level Transformer
* Metadata-Based Neural Network
* Graph Neural Network (GCN)
* Cross-Attention Feature Fusion

The model learns lexical, structural, and relational characteristics of URLs to accurately identify phishing websites and generalize to previously unseen attacks.

---

## 🎯 Objectives

* Detect phishing URLs with high accuracy.
* Learn URL patterns automatically without manual feature engineering.
* Combine lexical, structural, and relational information.
* Improve detection of previously unseen phishing URLs.
* Build a scalable and robust phishing detection framework.

---

## 🏗️ Proposed Architecture

The proposed system consists of four major components:

### 1. Transformer Module

Extracts lexical and sequential URL patterns using character-level embeddings and self-attention mechanisms.

### 2. Metadata Neural Network

Extracts structural information such as:

* URL Length
* Number of Dots
* Number of Digits
* Number of Hyphens
* Entropy Score
* Suspicious Keyword Presence

### 3. Graph Neural Network (GCN)

Models relationships among domains using graph-based learning.

### 4. Cross-Attention Fusion

Combines features extracted from all modules and generates a unified representation for final classification.

---

## 📂 Project Structure

```text
Phishing-Attack-Detection/
│
├── PhiUSIIL_Dataset_Model.ipynb
│   └── Training and evaluation on PhiUSIIL Dataset
│
├── StealthPhisher2025_Model.ipynb
│   └── Training and evaluation on StealthPhisher2025 Dataset
│
├── README.md
│
└── requirements.txt
```

---

## 📊 Datasets Used

### PhiUSIIL Phishing URL Dataset

A benchmark phishing URL dataset containing legitimate and phishing URLs with labeled samples for supervised learning.

### StealthPhisher2025 Dataset

A modern phishing dataset containing realistic and highly obfuscated phishing URLs designed to simulate real-world phishing attacks.

---

## ⚙️ Technologies Used

### Programming Language

* Python 3.x

### Deep Learning Frameworks

* PyTorch
* PyTorch Geometric

### Data Processing

* Pandas
* NumPy
* Scikit-learn

### Visualization

* Matplotlib
* Seaborn

### Development Environment

* Google Colab

---

## 🔄 Methodology

### Step 1: Data Preprocessing

* URL Cleaning
* Character Encoding
* Feature Extraction
* Normalization

### Step 2: Transformer-Based Feature Learning

* Character Embedding
* Multi-Head Self-Attention
* Lexical Feature Extraction

### Step 3: Metadata-Based Structural Learning

* URL Length
* Digit Count
* Special Character Analysis
* Entropy-Based Features

### Step 4: Graph Construction

* Domain Extraction
* KNN-Based Graph Generation

### Step 5: Graph Neural Network

* Graph Convolution Layers
* Relational Feature Learning

### Step 6: Cross-Attention Fusion

* Feature Integration
* Attention Weight Calculation

### Step 7: Classification

* Fully Connected Layers
* Sigmoid Activation
* Binary Classification

---

## 🚀 How to Run

### Clone Repository

```bash
git clone https://github.com/your-username/phishing-attack-detection.git
cd phishing-attack-detection
```

### Install Required Packages

```bash
pip install -r requirements.txt
```

### Launch Jupyter Notebook

```bash
jupyter notebook
```

Run either:

```text
PhiUSIIL_Dataset_Model.ipynb
```

or

```text
StealthPhisher2025_Model.ipynb
```

depending on the dataset you want to train and evaluate.

---

## 📈 Performance Results

### PhiUSIIL Dataset

| Metric    | Score  |
| --------- | ------ |
| Accuracy  | 99.82% |
| Precision | 99.70% |
| Recall    | 99.98% |
| F1-Score  | 99.84% |
| ROC-AUC   | 99.88% |

### StealthPhisher2025 Dataset

| Metric    | Score  |
| --------- | ------ |
| Accuracy  | 99.71% |
| Precision | 99.98% |
| Recall    | 99.47% |
| F1-Score  | 99.72% |
| ROC-AUC   | 99.85% |

---

## 🔬 Ablation Study

Different model variants were evaluated to understand the contribution of each component.

### Variants Tested

* Full Model
* Without Transformer
* Without Metadata Features
* Without GNN
* Without Fusion Layer

### Key Findings

* Metadata features contribute significantly to phishing detection.
* Transformer improves lexical pattern learning.
* GNN captures domain-level relationships.
* Cross-attention improves overall feature integration.

---

## 📊 Evaluation Metrics

The model is evaluated using:

* Accuracy
* Precision
* Recall
* F1-Score
* ROC-AUC
* Confusion Matrix

---

## 💡 Key Contributions

✅ Hybrid Deep Learning Architecture

✅ Transformer-Based URL Understanding

✅ Metadata-Based Structural Analysis

✅ Graph Neural Network Relational Learning

✅ Cross-Attention Feature Fusion

✅ High Detection Accuracy on Multiple Datasets

---

## 🔮 Future Work

* Real-Time Phishing Detection
* Browser Extension Integration
* DNS-Based Feature Integration
* Webpage Content Analysis
* Explainable AI for Security Systems
* Large-Scale Production Deployment

---

## 👨‍💻 Authors

* Deepak Das Tatwa
* Anurag Nayak
* Anup Bamrel
* Losta Roy Bikram Sah

Department of Computer Science and Engineering

SRM University AP, Andhra Pradesh

---

## 📜 License

This project is developed for academic and research purposes only.
