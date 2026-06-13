# Gastrointestinal Endoscopic Image Classification with Explainable AI

## Overview

This project focuses on the automated classification of gastrointestinal (GI) endoscopic images using state-of-the-art pre-trained Convolutional Neural Networks (CNNs) and Explainable Artificial Intelligence (XAI) techniques.

The primary objective is to develop an accurate and interpretable deep learning framework capable of assisting medical professionals in identifying gastrointestinal abnormalities from endoscopic images. Beyond classification performance, the project emphasizes model transparency through visual explanation methods, enabling a deeper understanding of model predictions.

---

## Dataset

The dataset consists of gastrointestinal endoscopic images collected during clinical endoscopic procedures. It contains a diverse range of gastrointestinal conditions, including:

* Polyps
* Ulcers
* Bleeding
* Inflammation
* Normal gastrointestinal anatomy

### Challenges

The dataset presents several real-world challenges commonly encountered in endoscopic imaging:

* Variations in illumination and lighting conditions
* Different camera angles and viewpoints
* Motion blur and image artifacts
* Intra-class similarities and inter-class variations

These challenges make the dataset suitable for developing robust and clinically relevant computer vision models.

---

## Project Objectives

### Phase I: Deep Learning-Based Classification ✅

Implement and evaluate multiple pre-trained CNN architectures for gastrointestinal image classification.

Models explored:

* ResNet50
* MobileNet
* VGG16
* Xception

Tasks performed:

* Transfer Learning
* Data Preprocessing
* Model Fine-tuning
* Performance Evaluation
* Comparative Analysis of Architectures

### Phase II: Explainable AI (XAI) Analysis ✅

To improve model transparency and trustworthiness, several explainability techniques were integrated.

Implemented methods:

* Grad-CAM
* SHAP
* LIME
* Occlusion Sensitivity

Objectives:

* Visualize important image regions influencing predictions
* Understand model decision-making behavior
* Compare explanations across different CNN architectures
* Identify potential biases and failure cases

### Phase III: Ground Truth Validation (In Progress 🚧)

Upcoming work focuses on validating XAI explanations against expert-annotated ground truth regions.

Planned tasks:

* Compare explanation maps with clinically relevant regions
* Quantitatively evaluate localization performance
* Measure agreement between XAI outputs and expert annotations
* Analyze explanation reliability across models

---

## Methodology

### Data Preparation

* Image preprocessing and normalization
* Dataset splitting into training, validation, and test sets
* Data augmentation for improved generalization

### Model Training

Each CNN architecture is trained using transfer learning:

1. Load pre-trained weights from ImageNet.
2. Replace the classification head.
3. Fine-tune selected layers.
4. Evaluate performance on unseen test data.

### Explainability Pipeline

For each trained model:

1. Generate predictions.
2. Produce explanation maps using XAI methods.
3. Visualize highlighted regions.
4. Compare explanations across methods and architectures.

---

## Technologies Used

### Programming Language

* Python

### Deep Learning Frameworks

* TensorFlow
* Keras

### Explainability Libraries

* SHAP
* LIME

### Data Analysis & Visualization

* NumPy
* Pandas
* Matplotlib
* Seaborn

### Development Environment

* Jupyter Notebook
* Google Colab

---

---

## Current Status

| Phase | Description                    | Status         |
| ----- | ------------------------------ | -------------- |
| I     | CNN-based Classification       | ✅ Completed    |
| II    | Explainable AI Analysis        | ✅ Completed (Partially)   |
| III   | Ground Truth Validation of XAI | 🚧 In Progress |

---

## Future Work

* Ground-truth validation of explanation maps
* Quantitative evaluation of XAI methods
* Clinical expert assessment
* Ensemble learning approaches
* Deployment as a web-based diagnostic support tool

---

## Expected Impact

This project aims to bridge the gap between high-performance medical image classification and model interpretability. By combining deep learning with explainable AI, the framework seeks to improve trust, transparency, and adoption of AI-assisted diagnostic systems in gastrointestinal healthcare.

---

## Author

**Vignesh Thangabalan**

B.Tech Computer Science Engineering
Jawaharlal Nehru University, New Delhi

