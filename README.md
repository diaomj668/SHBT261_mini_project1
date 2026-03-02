# SHBT261_mini_project1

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

## Usage

1. **Clone the repository:**
   git clone https://github.com/YOUR_USERNAME/caltech101-classification.git
   cd caltech101-classification

2. Update BASE_DIR and DATA_DIR in the notebook to match your local paths.
  
3. Run the Jupyter notebook: jupyter notebook 00_merged_all_models.ipynb
  
4. Execute cells in order. Results (checkpoints, figures, tables) will be saved to the results/ directory.

## Results

| Model | Test Accuracy |
|-------|---------------|
| HOG + Linear SVM | ~62% |
| ResNet18 | ~93% |
| EfficientNet-B0 | ~92% |

**Best ablation configuration:** ResNet18, 128×128, no augmentation, Adam — **93.93%** test accuracy.
