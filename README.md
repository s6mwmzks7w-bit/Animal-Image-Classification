# Animal Image Classification

## Project Overview

This Deep Learning project focuses on classifying 37 cat and dog breeds using the Oxford-IIIT Pet Dataset.

The project compares a custom Convolutional Neural Network (AnimalCNN) with a pretrained ResNet18 model. Several experiments were conducted to evaluate model performance, generalization, and computational efficiency.

## Project Files

- [Final Project Report (PDF)](Deep_Learning_Project_Report.pdf)
- [Jupyter Notebook](Animal_Image_Classification.ipynb)

## Dataset

- **Dataset:** Oxford-IIIT Pet
- **Number of classes:** 37
- **Training images:** 2,944
- **Validation images:** 736
- **Testing images:** 3,669
- **Total images:** 7,349

## Models

### Model A: Custom CNN (AnimalCNN)

- Test Accuracy: 8.34%
- Test Macro F1: 6.45%

### Model B: Pretrained ResNet18

- Test Accuracy: 87.00%
- Test Macro F1: 86.86%

## Experiments

The following experiments were conducted:

- Learning rate comparison (0.0001 vs 0.001)
- Data augmentation vs. no augmentation
- Label Smoothing (0.1)
- Repeated experiments using three random seeds

## Results

- ResNet18 Test Accuracy: 87.00%
- ResNet18 Test Macro F1: 86.86%
- No Augmentation Test Accuracy: 88.20%
- No Augmentation Test Macro F1: 87.98%
- Label Smoothing Test Accuracy: 87.44%
- Label Smoothing Test Macro F1: 87.25%

### 3-Seed Evaluation (No Augmentation)

The main ResNet18 experiment without data augmentation was repeated using three random seeds.

- Mean Accuracy: 87.36% ± 0.42%
- Mean Macro F1: 87.11% ± 0.43%

## Technologies

- Python
- PyTorch
- Torchvision
- Scikit-learn
- Matplotlib
- Kaggle GPU (NVIDIA Tesla T4)

## Trained Model Checkpoints

The trained ResNet18 model checkpoints are available on Google Drive.

[Download Trained Models](https://drive.google.com/drive/folders/10ZnL9EKNhAYbY_aLxsYYWZdpvrHxQ85X?usp=sharing)

### Available Files

- `ResNet18_model.pth`
- `ResNet18_LR001.pth`
- `ResNet18_NoAug.pth`

## Reproducibility

### Environment

- Python
- PyTorch
- Torchvision
- Scikit-learn
- Matplotlib
- GPU: NVIDIA Tesla T4 (Kaggle)

### Dataset Preparation

The project uses the Oxford-IIIT Pet Dataset, containing 37 classes.

The dataset is divided into:

- Training: 2,944 images
- Validation: 736 images
- Testing: 3,669 images

### Training and Evaluation

1. Open the Jupyter Notebook in Kaggle.
2. Enable GPU acceleration (NVIDIA Tesla T4).
3. Prepare the Oxford-IIIT Pet Dataset.
4. Run the notebook cells in order to train the models and perform the experiments.
5. Evaluate the models using Test Accuracy and Macro F1-score.

### Random Seeds and Training Configuration

The main ResNet18 comparison was repeated using three random seeds:

- 42
- 123
- 2026

The experiments used:

- Training epochs: 10
- Batch size: 32
- Main learning rate: 0.0001

## Project Structure

```text
Animal-Image-Classification/
│
├── README.md
├── Animal_Image_Classification.ipynb
├── Deep_Learning_Project_Report.pdf
├── AnimalCNN_model[1].pth
├── Experiment1_LR001[1].json
├── Experiment2_NoAug[1].json
├── ModelA_results[1].json
├── ModelB_results[1].json
└── final_results[1].json
```

## Conclusion

The experiments show that the pretrained ResNet18 model significantly outperformed the custom AnimalCNN model on the Oxford-IIIT Pet classification task.

The project also investigated the effects of learning rate, data augmentation, and Label Smoothing. Repeated experiments with three random seeds provided an estimate of the variability of the model's performance.
