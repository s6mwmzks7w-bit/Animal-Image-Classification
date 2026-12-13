# Animal Image Classification

## Project Overview

Deep Learning project for classifying 37 cat and dog breeds using the Oxford-IIIT Pet Dataset.

## Dataset

- Dataset: Oxford-IIIT Pet
- Number of classes: 37
- Training images: 2,944
- Validation images: 736
- Testing images: 3,669
- Total images: 7,349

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
- Matplotlib
- Kaggle GPU (Tesla T4)

## Trained Model Checkpoints

The trained ResNet18 model checkpoints are available on Google Drive.

[Download Trained Models](https://drive.google.com/drive/folders/10ZnL9EKNhAYbY_aLxsYYWZdpvrHxQ85X?usp=sharing)

### Available Files

- ResNet18_model.pth
- ResNet18_LR001.pth
- ResNet18_NoAug.pth

## Reproducibility

### Environment

- Python
- PyTorch
- Torchvision
- Scikit-learn
- Matplotlib
- GPU: NVIDIA Tesla T4 (Kaggle)

### Dataset Preparation

The project uses the Oxford-IIIT Pet Dataset with 37 classes.

The dataset is divided into:
- Training: 2,944 images
- Validation: 736 images
- Testing: 3,669 images

### Training and Evaluation

1. Open the Jupyter Notebook in Kaggle.
2. Enable GPU acceleration (Tesla T4).
3. Prepare the Oxford-IIIT Pet Dataset.
4. Run the notebook cells in order to train the models and perform the experiments.
5. Evaluate the models using Test Accuracy and Macro F1-score.

### Random Seeds

The main ResNet18 comparison was repeated using three random seeds: 42, 123, and 2026.

The experiments used 10 training epochs and a batch size of 32.
