# Comparative Analysis of CNN and Transformer Architectures with Classical and Transformer-Based Feature Selection for Rice and Tomato Disease Detection

## Overview

This project presents a comparative analysis of CNN and Transformer-based deep learning architectures for rice and tomato disease detection using deep feature extraction and feature selection techniques.

The study evaluates multiple pretrained deep learning models and analyzes the impact of feature selection on classification performance, dimensionality reduction, and computational efficiency.

---

# Objectives

* Compare CNN and Transformer architectures for crop disease detection
* Extract deep feature representations from pretrained models
* Apply classical and Transformer-based feature selection methods
* Reduce feature dimensionality while maintaining strong classification performance
* Analyze model interpretability using Grad-CAM visualization

---

# Models Used

## CNN Models

* ResNet50
* EfficientNet-B4
* DenseNet121

## Transformer Models

* DeiT-S
* Swin-T
* ViT-B/16

---

# Feature Selection Techniques

## Classical Feature Selection

* Principal Component Analysis (PCA)
* SelectKBest
* Linear Discriminant Analysis (LDA)

## Transformer-Based Feature Selection

* Transformer-Based Feature Selection (TFS)

---

# Methodology

```text id="b12d5e"
Dataset Preparation
        ↓
Baseline Model Training
        ↓
Deep Feature Extraction
        ↓
Feature Selection
        ↓
Classification & Evaluation
        ↓
Grad-CAM Visualization
```

---

# Dataset

The dataset contains rice and tomato leaf disease images belonging to 15 classes.

## Preprocessing

* Image resizing
* Data augmentation
* Train / Validation / Test split
* Normalization

---

# Transfer Learning

All deep learning models were initialized using ImageNet pretrained weights and fine-tuned for crop disease classification.

---

# Transformer-Based Feature Selection (TFS)

The proposed TFS framework converts extracted feature vectors into token representations and applies a lightweight Transformer encoder with self-attention mechanisms to identify important feature groups dynamically.

---

# Evaluation Metrics

The project uses:

* Accuracy
* Precision
* Recall
* F1-score
* Top-5 Accuracy
* Confusion Matrix
* ROC Curve

---

# Experimental Results

## Baseline Model Accuracy

| Model           | Accuracy (%) |
| --------------- | ------------ |
| ResNet50        | 98.92        |
| EfficientNet-B4 | 99.00        |
| DenseNet121     | 98.83        |
| DeiT-S          | 98.50        |
| Swin-T          | 98.83        |
| ViT-B/16        | 97.17        |

---

# Key Observations

* Feature selection reduced feature dimensionality significantly
* LDA achieved the highest feature reduction
* TFS provided adaptive attention-based feature selection
* EfficientNet-B4 and Swin-T achieved strong overall performance
* Grad-CAM visualization improved interpretability

---

# Repository Structure

```text id="w7z8q9"
crop-disease-detection/
│
├── notebooks/
├── models/
├── feature_selection/
├── gradcam/
├── results/
├── requirements.txt
└── README.md
```

---

#Links

Dataset: https://www.kaggle.com/datasets/ananda2005/crop-disease-clean
Models files: https://www.kaggle.com/datasets/ananda2005/crop-disease-models
Extracted features: https://www.kaggle.com/datasets/ananda2005/crop-disease-features
Feature Selections files: https://www.kaggle.com/datasets/ananda2005/crop-disease-features

# Research Focus

This project focuses on:

* CNN vs Transformer comparison
* Classical vs attention-based feature selection
* Deep feature extraction
* Dimensionality reduction analysis
* Explainable AI visualization

---

# Authors

* Dr. S. Subbulakshmi
* AP Athul Raaj
* Anand Anilkumar
* Gautham Krishna V

Department of Computer Science and Applications
Amrita Vishwa Vidyapeetham, Amritapuri, India
