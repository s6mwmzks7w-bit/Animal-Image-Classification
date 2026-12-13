# Animal Image Classification

## Project Overview

Deep Learning project for classifying 37 cat and dog breeds using the Oxford-IIIT Pet Dataset.

## Dataset

- Dataset: Oxford-IIIT Pet
- Number of classes: 37
- Training images: 3,680
- Testing images: 3,669

## Models

- **Model A: Custom CNN (AnimalCNN)**
  - Test Accuracy: 8.34%
  - Test Macro F1: 6.45%
- **Model B: Pretrained ResNet18**
  - Test Accuracy: 87.00%
  - Test Macro F1: 86.86%

## Experiments

- Learning rate comparison (0.0001 vs 0.001)
- Data augmentation vs no augmentation
- Label Smoothing (0.1)
- Repeated experiments with 3 random seeds

## Results

- ResNet18 Test Accuracy: 87.00%
- ResNet18 Test Macro F1: 86.86%
- No Augmentation Test Accuracy: 88.20%
- No Augmentation Test Macro F1: 87.98%
- Label Smoothing Test Accuracy: 87.44%
- Label Smoothing Test Macro F1: 87.25%

### 3-Seed Evaluation

- Mean Accuracy: 87.36% ± 0.42%
- Mean Macro F1: 87.11% ± 0.43%

## Technologies

- Python
- PyTorch
- Torchvision
- Scikit-learn
- Kaggle GPU (Tesla T4)

## Trained Model Checkpoints

The trained ResNet18 model checkpoints are available on Google Drive.

[Download Trained Models](https://drive.google.com/drive/folders/10ZnL9EKNhAYbY_aLxsYYWZdpvrHxQ85X?usp=sharing)

### Available Files

- ResNet18_model.pth
- ResNet18_LR001.pth
- ResNet18_NoAug.pth
