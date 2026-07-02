# Deep Learning Image Classifier

[![MIT License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Python Version](https://img.shields.io/badge/Python-3.9%2B-blue.svg)](https://python.org)
[![Category](https://img.shields.io/badge/Category-Deep%20Learning%20/%20Computer%20Vision-brightgreen.svg)]()

This repository contains the complete implementation and artifacts for the **Deep Learning Image Classifier** project. 

## 📖 Overview
A Deep Learning Convolutional Neural Network (CNN) trained in TensorFlow/Keras to classify image sets with transfer learning support.

---

## 🔍 Problem Statement & Objectives
* **Problem Statement:** Visual quality control or image cataloging in factories and warehouses is slow and error-prone when done by humans.
* **Objective:** Build a deep learning classifier utilizing CNNs and MobileNetV2 features to achieve high classification accuracy.

---

## 🛠 Tech Stack & Methodology
* **Dataset Used:** CIFAR-10 or custom product catalog images.
* **Primary Technologies:** Python, TensorFlow, Keras, NumPy, OpenCV.
* **Key Methods:** Data augmentation, spatial pooling, transfer learning, dropout regularization, softmax cross-entropy minimization.

---

## 📈 Results Summary
Achieved a multi-class test accuracy of 92.4% using MobileNetV2 feature extraction and fine-tuning on top dense layers.

---

## 📂 Repository Structure
```text
cnn-image-classifier-tensorflow/
├── data/                  # Raw and preprocessed dataset folders (gitignored)
├── docs/                  # Project documentations and specifications
├── images/                # Visualization charts, dashboards, and schematics
├── models/                # Trained serialization model files (.pkl, .h5, etc.)
├── notebooks/             # Step-by-step Jupyter development notebooks
│   └── cnn-image-classifier-tensorflow_development.ipynb
├── src/                   # Production-ready Python source code scripts
│   └── src/train.py
├── .gitignore             # Standard Python ignore file
├── LICENSE                # MIT Open-source license
├── README.md              # Detailed repository handbook
└── requirements.txt       # Environment dependencies list
```

---

## 🚀 Installation & Usage

1. **Clone the repository:**
   ```bash
   git clone https://github.com/mennaelzayat/cnn-image-classifier-tensorflow.git
   cd cnn-image-classifier-tensorflow
   ```

2. **Set up virtual environment & install requirements:**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows use: venv\Scripts\activate
   pip install -r requirements.txt
   ```

3. **Run the model training or dashboard:**
   ```bash
   python src/train.py
   ```

---

## 🎓 Author & Contact
* **Name:** Menna Elzayat
* **Graduation:** June 2026 (IT Graduate, Tanta University)
* **LinkedIn:** [menna-elzayat](https://linkedin.com/in/menna-elzayat-686916272)
* **GitHub:** [mennaelzayat](https://github.com/mennaelzayat)
