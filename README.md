# Cancer Detection using Convolutional Neural Networks (CNN)

## Project Overview

This project builds a **Convolutional Neural Network (CNN)** model to
classify histopathology images of breast tissue into **benign
(non-cancerous)** or **malignant (cancerous)** categories.

Medical image analysis is an important application of deep learning.
CNNs can automatically learn spatial patterns such as textures, shapes,
and edges from images, making them well suited for detecting
abnormalities in medical scans.

The objective of this project is to demonstrate how deep learning can
assist in **automated cancer detection** using image classification
techniques.

------------------------------------------------------------------------

## Problem Statement

Manual diagnosis of cancer from histopathology images requires
significant expertise and time. Human analysis can also be subjective
and prone to inconsistencies.

This project aims to: - Build an automated image classification model -
Train a CNN to identify patterns associated with malignant tissue -
Classify images into **benign** or **malignant** categories

------------------------------------------------------------------------

## Dataset

The dataset consists of **histopathology images of breast tissue
samples** labeled as:

-   **0 -- Benign (Non-cancerous)**
-   **1 -- Malignant (Cancerous)**

The dataset is divided into: - Training dataset - Validation dataset -
Test dataset

Images are stored in directories corresponding to their class labels.

------------------------------------------------------------------------

## Data Preprocessing

### Image Resizing

All images are resized to a fixed dimension so they can be processed by
the CNN model.

### Normalization

Pixel values are scaled from **0--255 to 0--1** to improve training
stability and model convergence.

### Data Augmentation

To improve generalization and reduce overfitting, several augmentation
techniques are applied:

-   Rotation
-   Zoom
-   Horizontal flip
-   Shearing

Data augmentation increases dataset diversity without requiring
additional images.

------------------------------------------------------------------------

## Model Architecture

The Convolutional Neural Network consists of multiple layers:

### Convolutional Layers

Extract spatial features such as edges, textures, and patterns from
images.

### Activation Function

**ReLU (Rectified Linear Unit)** introduces non-linearity and improves
training performance.

### Pooling Layers

**MaxPooling** reduces spatial dimensions and extracts dominant
features.

### Flatten Layer

Converts feature maps into a 1D vector for the dense layers.

### Fully Connected Layers

Dense layers learn complex relationships between extracted features.

### Output Layer

A **sigmoid activation function** is used for binary classification:

-   0 → Benign\
-   1 → Malignant

------------------------------------------------------------------------

## Model Compilation

The model is compiled using:

-   **Loss Function:** Binary Crossentropy
-   **Optimizer:** Adam
-   **Evaluation Metric:** Accuracy

These settings are commonly used for binary image classification
problems.

------------------------------------------------------------------------

## Model Training

The model is trained using the training dataset and validated on the
validation dataset. During training, the CNN learns patterns that
distinguish malignant tissue from benign tissue.

Training performance is monitored using:

-   Training Accuracy
-   Validation Accuracy
-   Training Loss
-   Validation Loss

------------------------------------------------------------------------

## Model Evaluation

After training, the model is evaluated using the test dataset to measure
how well it generalizes to unseen data.

Evaluation helps determine: - Model accuracy - Overfitting or
underfitting - Model reliability for classification tasks

------------------------------------------------------------------------

## Results

The CNN successfully learns visual features from histopathology images
and is able to classify cancer images with strong accuracy.

Key observations: - Accuracy improves across training epochs - Data
augmentation helps reduce overfitting - CNN models are effective for
medical image classification tasks

------------------------------------------------------------------------

## Technologies Used

-   Python
-   TensorFlow
-   Keras
-   NumPy
-   Matplotlib
-   Jupyter Notebook

------------------------------------------------------------------------

## Project Structure

    pgdds-cancer-cnn-assignment/
    │
    ├── shreya_somkuwar_nn.ipynb   # Main notebook with model implementation
    └── README.md                  # Project documentation

------------------------------------------------------------------------

## Future Improvements

Potential improvements to enhance the model:

-   Implement **transfer learning (ResNet, VGG16, EfficientNet)**
-   Add **confusion matrix and ROC-AUC evaluation**
-   Perform **hyperparameter tuning**
-   Use **Grad-CAM visualization for model explainability**

------------------------------------------------------------------------

## Resume Description

Designed and trained a **Convolutional Neural Network (CNN)** for breast
cancer histopathology image classification using TensorFlow/Keras,
implementing image preprocessing, data augmentation, and model
evaluation to automate benign vs malignant tissue detection.
