# Brain Tumour MRI Classification

## Overview

This project focuses on multi-class classification of brain tumour MRI images using transfer learning. The goal is to accurately classify MRI scans into five distinct tumour categories while ensuring model interpretability using Grad-CAM.

---

## Objective

To build and compare multiple pre-trained deep learning models for brain tumour classification and identify the best-performing architecture.

---

## Dataset

* Source: Brain Tumour MRI Dataset (Kaggle)
* Type: Multi-class image classification
* Number of classes: 5 distinct tumour categories

---

## Methodology

### Data Preprocessing

* Image resizing and normalization
* Data augmentation techniques applied to improve generalization
* Dataset loading using PyTorch DataLoader

### Model Development

Implemented and fine-tuned the following transfer learning models:

* ResNet50
* VGG16
* DenseNet121
* EfficientNet-B0

### Training Details

* Framework: PyTorch
* Loss Function: CrossEntropyLoss
* Optimizer: Adam
* Transfer learning with fine-tuning of pre-trained weights

### Model Interpretability

* Applied Grad-CAM (Gradient-weighted Class Activation Mapping)
* Visualized important regions in MRI images influencing model predictions

---

## Results

| Model           | Accuracy |
| --------------- | -------- |
| ResNet50        | 94.75%   |
| DenseNet121     | 94.38%   |
| VGG16           | 93.50%   |
| EfficientNet-B0 | 87.62%   |

### Best Model

* Model: ResNet50
* Accuracy: 94.75%

ResNet50 achieved the highest accuracy and demonstrated strong performance across all classes.

---

## Model Checkpoints

* ResNet50: `/kaggle/working/saved_models/resnet50_full.pth`
* VGG16: `/kaggle/working/saved_models/vgg16_full.pth`
* DenseNet121: `/kaggle/working/saved_models/densenet121_full.pth`
* EfficientNet-B0: `/kaggle/working/saved_models/efficientnet_b0_full.pth`

---

## Technologies Used

* Python
* PyTorch
* Torchvision
* NumPy
* Matplotlib
* Scikit-learn

---

## Project Structure

* brain_tumor.ipynb: Main notebook with training and evaluation pipeline
* saved_models/: Contains trained model checkpoints

---

## How to Run

1. Download dataset from Kaggle
2. Update dataset paths in the notebook
3. Run all cells sequentially
4. Load saved model checkpoints for inference (optional)

---

## Key Highlights

* Implemented multiple transfer learning architectures
* Achieved high accuracy with ResNet50
* Used Grad-CAM for model interpretability
* Performed comparative analysis across models

---

## Future Improvements

* Hyperparameter tuning for further performance gains
* Deployment using Streamlit for real-time predictions
* Integration with clinical decision-support systems

---

## Author

Sneha Gupta
B.Tech Computer Science Student
Aspiring Data Analyst and Data Scientist
