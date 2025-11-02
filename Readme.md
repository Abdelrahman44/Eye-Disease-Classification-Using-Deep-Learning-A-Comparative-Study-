# Eye Disease Classification Using Deep Learning

This repository contains the implementation of a deep learning-based system for automated retinal disease classification, focusing on detecting diabetic retinopathy, glaucoma, cataracts, and normal cases from fundus images. The project evaluates multiple convolutional neural network (CNN) architectures, data augmentation techniques, and regularization strategies to address challenges like small datasets and overfitting, achieving a state-of-the-art F1-score of 98.58% with MobileNet_V2. The work is designed for deployment in resource-constrained clinical settings, such as teleophthalmology, to enhance early detection and prevent vision loss.

## Table of Contents
- [Project Overview](#project-overview)
- [Dataset](#dataset)
- [Model Architectures](#model-architectures)
- [Installation](#installation)
- [Usage](#usage)
- [Directory Structure](#directory-structure)
- [Results](#results)
- [Contributing](#contributing)
- [License](#license)
- [References](#references)
- [Contact](#contact)

## Project Overview
This study investigates deep learning for multi-class retinal disease classification using a dataset of 4,219 fundus images. The primary objectives are to:
- Evaluate a range of architectures (Custom CNN, ResNet18, ResNet50, MobileNet_V2, EfficientNet_B0, Vision Transformer) for performance and efficiency.
- Mitigate overfitting in small datasets using data augmentation (e.g., Mixup) and regularization (e.g., weight decay, stage-wise fine-tuning).
- Optimize lightweight models for edge deployment in low-resource clinical settings.

Key findings include MobileNet_V2’s superior performance (98.58% F1-score) with minimal computational cost (300M FLOPs), making it ideal for teleophthalmology. The project addresses domain mismatches in pre-trained models and highlights the efficacy of hybrid regularization strategies.

## Dataset
The dataset comprises 4,219 retinal fundus images from public repositories (IDRiD, Ocular Recognition, HRF), categorized into:
- Cataract: 1,038 images
- Diabetic Retinopathy: 1,098 images
- Glaucoma: 1,007 images
- Normal: 1,074 images

Images were preprocessed to 224x224 resolution with bilinear interpolation and normalized using ImageNet statistics. The dataset is split into:
- Training: 80% (3,375 images)
- Validation: 10% (422 images)
- Test: 10% (422 images)

Stratified sampling ensures class balance, and a fixed seed (42) ensures reproducibility.

## Model Architectures
The following architectures were evaluated:
- **Custom CNN**: 3 convolutional layers, ~1.5M parameters, baseline model.
- **ResNet18 & ResNet50**: Pre-trained on ImageNet, 11.5M and 23M parameters, respectively.
- **MobileNet_V2**: Lightweight with depthwise separable convolutions, ~3.5M parameters, 300M FLOPs.
- **EfficientNet_B0**: Compound scaling, ~5.3M parameters, 390M FLOPs.
- **Vision Transformer (ViT-B/16)**: Patch-based transformer, ~86M parameters, 17B FLOPs.

