# 🧠 ResNet18 from Scratch on CIFAR-10 (PyTorch)

This project implements a **ResNet18 neural network from scratch using PyTorch** and trains it on the CIFAR-10 dataset. The goal is to understand deep residual learning, convolutional architectures, and training pipelines without using pretrained models.

---

## 🚀 Features

- Custom implementation of ResNet18
- Residual blocks with shortcut connections
- Batch Normalization + ReLU
- Adaptive Average Pooling
- Training on CIFAR-10 dataset
- SGD optimizer with momentum
- Learning rate scheduler (StepLR)
- Model checkpoint saving
- Evaluation on test dataset

---

## 📊 Results

- Train Accuracy: ~92%
- Test Accuracy: ~85% (best)
- Dataset: CIFAR-10 (10 classes)

---

## 📁 Project Structure

├── model.py # ResNet18 architecture
├── train.py # Training loop
├── test.py # Evaluation script
├── requirements.txt
└── README.md

## 🧱 Model Architecture

ResNet18 consists of:

- Initial Conv Layer (3×3, 64 filters)
- 4 Residual Stages:
  - 64 channels × 2 blocks
  - 128 channels × 2 blocks
  - 256 channels × 2 blocks
  - 512 channels × 2 blocks
- Global Average Pooling
- Fully Connected Layer (10 classes)

---

## 📦 Dataset

CIFAR-10 dataset contains:

- 60,000 images (32×32 RGB)
- 10 classes:
  - airplane
  - automobile
  - bird
  - cat
  - deer
  - dog
  - frog
  - horse
  - ship
  - truck

---

## ⚙️ Installation

pip install -r requirements.txt