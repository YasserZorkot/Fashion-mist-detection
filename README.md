# Fashion MNIST Image Classification using Convolutional Neural Networks

A deep learning project that classifies clothing images from the Fashion MNIST dataset using a Convolutional Neural Network (CNN) built with TensorFlow and Keras. The project demonstrates the complete workflow of image preprocessing, model development, training, evaluation, and prediction.

---

# Project Overview

The objective of this project is to accurately classify grayscale images of clothing into one of ten categories. A custom CNN is developed to automatically learn visual features from the dataset, enabling robust image classification without manual feature engineering.

---

# Features

* Image preprocessing and normalization
* One-hot label encoding
* Convolutional Neural Network implementation
* Dropout regularization
* Model training and validation
* Performance evaluation
* Prediction on unseen images
* Model saving for future inference

---

# Dataset

The project uses the **Fashion MNIST** dataset provided by TensorFlow.

The dataset contains **70,000** grayscale images of size **28 × 28** pixels divided into **10 clothing categories**.

Dataset split:

* 60,000 training images
* 10,000 test images

---

# Technologies Used

* Python
* TensorFlow / Keras
* NumPy
* Matplotlib

---

# Model Architecture

The CNN consists of:

* Convolutional layer (32 filters)
* Convolutional layer (64 filters)
* Max Pooling layer
* Flatten layer
* Dropout layers
* Dense hidden layer (128 neurons)
* Softmax output layer (10 classes)

The model is trained using the **Nadam optimizer** with categorical cross-entropy loss.

---

# Training

Training includes:

* Image normalization
* One-hot encoding of class labels
* CNN training for 15 epochs
* Batch size of 64
* Validation on the test dataset during training

---

# Results

| Metric            |      Value |
| ----------------- | ---------: |
| Training Accuracy | **96.13%** |
| Test Accuracy     | **93.18%** |
| Training Loss     | **0.1010** |
| Test Loss         | **0.2425** |

The convolutional neural network achieved **93.18% accuracy** on the Fashion MNIST test set after 15 epochs. The model was also tested on nine external clothing images and produced the expected class for each image.

---

# Evaluation

Model performance was assessed using:

* Accuracy
* Loss
* Training and validation curves
* Prediction visualization

---

# Installation

Clone the repository:

```bash
git clone https://github.com/yourusername/fashion-mnist-classification.git
cd fashion-mnist-classification
```

Install the required libraries:

```bash
pip install tensorflow numpy matplotlib
```
