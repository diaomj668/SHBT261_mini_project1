# SHBT261_mini_project1

## Caltech-101 Image Classification

Image classification on [Caltech-101](https://data.caltech.edu/records/mzrjq-6wc02) using classical and deep learning approaches.

## Overview

This project compares three methods for classifying images into 101 object categories:

- **HOG + Linear SVM**: Classical baseline with hand-crafted features
- **ResNet18**: Transfer learning with a pretrained ResNet
- **EfficientNet-B0**: Transfer learning with a pretrained EfficientNet

An ablation study on ResNet18 evaluates the impact of image size, data augmentation, and optimizer choice.

## Requirements

- Python 3.8+
- PyTorch
- torchvision
- scikit-learn
- scikit-image
- pandas
- matplotlib
- seaborn

pip install torch torchvision scikit-learn scikit-image pandas matplotlib seaborn
