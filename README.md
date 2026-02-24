# neuralnetwork_assign1
Implementation of a 2-Layer Neural Network, Autoencoder (Undercomplete &amp; Sparse), and Restricted Boltzmann Machine from scratch using NumPy on MNIST dataset for Deep Learning coursework.
# Neural Network, Autoencoder and Restricted Boltzmann Machine (RBM) from Scratch

## Course Details
**Course Name:** Deep Learning  
**Course Code:** IS3332-1  
**Department:** Information Science & Engineering  
**Student Name:** Vamshika  

---

## 📌 Project Overview

This project presents the implementation of fundamental deep learning architectures from scratch using **Python and NumPy**, without relying on high-level deep learning frameworks such as PyTorch or TensorFlow for model construction.

The objective of this assignment is to gain a deep understanding of:

- Forward propagation
- Backpropagation algorithm
- Gradient-based optimization
- Representation learning
- Unsupervised learning techniques

The models are trained and evaluated on the MNIST handwritten digit dataset.

---

## 📊 Dataset Used

**Dataset:** MNIST Handwritten Digits  

- 60,000 training images  
- 10,000 testing images  
- 10 output classes (digits 0–9)  
- Image size: 28 × 28 grayscale  

### Preprocessing Steps:
- Images flattened to 784-dimensional vectors
- Pixel values normalized to range [0,1]
- One-hot encoding applied to labels

---

## 🧠 Models Implemented

### 1️⃣ Multi-Layer Perceptron (MLP)

Architecture:
- Input Layer: 784 neurons
- Hidden Layer: 128 neurons (ReLU activation)
- Output Layer: 10 neurons (Softmax activation)

Features:
- Manual forward propagation
- Manual backpropagation
- Cross-entropy loss
- Stochastic Gradient Descent (SGD)
- Hyperparameter tuning (learning rate, batch size, hidden units)

---

### 2️⃣ Autoencoder

Architecture:
- 784 → 64 → 784 (Undercomplete bottleneck structure)

Features:
- Sigmoid activation
- Mean Squared Error (MSE) loss
- Sparse regularization applied to latent space
- Image reconstruction capability
- Outlier detection using reconstruction error threshold

---

### 3️⃣ Restricted Boltzmann Machine (RBM)

Architecture:
- 784 visible units
- 64 hidden units

Features:
- Contrastive Divergence (CD-1) training
- Probabilistic latent representation learning
- Reconstruction-based learning

---

## ⚙️ Technologies Used

- Python 3
- NumPy
- Matplotlib
- Scikit-learn (for evaluation only)
- Google Colab (execution environment)

---

## 📈 Experimental Results

- MLP Classification Accuracy: ~92–94%
- Autoencoder Reconstruction Loss: ~0.02
- RBM reconstruction error decreases consistently across epochs

Training curves demonstrate stable convergence and effective learning behavior.

---


---

## ▶️ How to Run the Project

1. Open the notebook file in Google Colab.
2. Run all cells sequentially.
3. Observe:
   - Training loss and accuracy curves
   - Autoencoder reconstructions
   - Outlier detection results
   - RBM training output

No additional setup is required beyond standard Python libraries.

---

## 🎯 Learning Outcomes

This project strengthened understanding of:

- Mathematical foundations of neural networks
- Gradient computation and optimization
- Activation functions and loss functions
- Unsupervised feature learning
- Impact of hyperparameters on model performance

---

## 📜 Academic Integrity Statement

This project was developed as part of academic coursework for Deep Learning. All implementations were written for educational purposes to demonstrate conceptual understanding of neural network training and unsupervised learning techniques.
