<div align="center">

# Parkinson’s Disease Detection | Voice & MRI AI

**Comparative machine learning and deep learning for neurological disease classification**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-007F86?style=flat-square)
![Medical Imaging](https://img.shields.io/badge/Medical%20Imaging-334155?style=flat-square)

Academic AI project · 2025

</div>

## Overview

This project explores Parkinson's disease classification through two complementary data modalities: structured acoustic voice features and brain MRI images. Six independently trained classifiers are compared to investigate the capabilities of gradient boosting and convolutional neural networks in neurological disease research.

The repository contains separate modality-specific experiments; it does not implement a fused multimodal classifier.

## Experimental workflow

```mermaid
flowchart LR
    A[Voice features] --> B[Gradient boosting]
    C[MRI images] --> D[Convolutional networks]
    B --> E[Classification evaluation]
    D --> E
```

## Reported model performance

| Modality | Model | Reported accuracy |
| :--- | :--- | ---: |
| Voice | XGBoost | **94.87%** |
| Voice | CatBoost | **94.87%** |
| Voice | LightGBM | 92.31% |
| MRI | EfficientNet-B0 | **88.55%** |
| MRI | Simple CNN | 82.79% |
| MRI | ResNet50 | 79.08% |

These values were documented in the original project README. Training outputs and datasets are not committed, so the values have not been independently reproduced. Different datasets and evaluation splits mean the modalities should not be compared as a controlled head-to-head benchmark.

## Repository guide

| File | Purpose |
| :--- | :--- |
| [EfficientNet-B0](EfficientNetB0_Model_GPU_Graph_Final.py) | MRI classification with EfficientNet |
| [ResNet50](ResNet50_Model_GPU_Graph_Final.py) | MRI classification with ResNet |
| [Simple CNN](ImageDataGenerator_Model_GPU_Graph_Final.py) | Custom CNN and image transformations |
| [XGBoost](XGBoost%20Model.py) | Voice-feature classification |
| [LightGBM](LightGBM%20%20Model.py) | Voice-feature classification |
| [CatBoost](CatBoost%20Model.py) | Voice-feature classification |

Voice models read features including jitter, shimmer and other acoustic measures from `parkinsons.data`. MRI scripts use PyTorch image-folder datasets, training/validation metrics, confusion matrices and saved model weights.

## Getting started

```bash
git clone https://github.com/RaDoN135/AI_Project.git
cd AI_Project
python -m venv .venv
```

Activate the environment, then install the dependencies appropriate to the selected experiment.

```bash
pip install numpy pandas scikit-learn xgboost lightgbm catboost
pip install torch torchvision efficientnet-pytorch pillow matplotlib seaborn
```

For a compatible CUDA installation, use the instructions for your hardware from PyTorch.

Place the voice dataset in the working directory before running:

```bash
python "XGBoost Model.py"
python "LightGBM  Model.py"
python "CatBoost Model.py"
```

For MRI experiments, obtain the authorized image dataset and adjust the existing local dataset, output and sample-image paths inside the relevant script. The original scripts use machine-specific paths.

```bash
python EfficientNetB0_Model_GPU_Graph_Final.py
python ResNet50_Model_GPU_Graph_Final.py
python ImageDataGenerator_Model_GPU_Graph_Final.py
```

The repository does not include the datasets, trained weights or a pinned dependency environment.

## Limitations & responsible use

The voice scripts use stratified row-level train/test splitting; subject-independent validation is needed if recordings repeat across individuals. MRI dataset provenance and patient-level separation require verification before clinical interpretation. This is an educational research project, not a validated diagnostic system.

## Project context & rights

Introduction to Artificial Intelligence · Parkinson’s Disease Detection Project (2025).

No open-source license has been granted. Contact the respective rights holders for reuse permission.

[GitHub profile](https://github.com/RaDoN135)
