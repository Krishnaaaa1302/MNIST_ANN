MNIST Digit Classification using Artificial Neural Network (ANN)
📌 Project Overview

This project implements a handwritten digit classification system using an Artificial Neural Network (ANN) on the MNIST dataset.
The model classifies grayscale images of handwritten digits (0–9) with high accuracy using fully connected (Dense) layers.

The project is built using TensorFlow (Keras) and demonstrates:

Data preprocessing

Neural network design

Model training and evaluation

Loss and accuracy visualization

📊 Dataset Description

MNIST Dataset

60,000 training images

10,000 test images

Image size: 28 × 28

Grayscale images

Classes: Digits 0 to 9

Each image is flattened into a 784-dimensional vector before being fed into the ANN.

🧠 Model Architecture (ANN)
Input (28×28)
     ↓
Flatten (784 neurons)
     ↓
Dense (128 neurons, ReLU)
     ↓
Dense (10 neurons, Softmax)

Key Components

Flatten Layer: Converts 2D images into 1D vectors

Hidden Layer: Learns feature representations

Output Layer: Produces class probabilities

⚙️ Technologies Used

Python 3.x

TensorFlow / Keras

NumPy

Matplotlib

🧪 Model Compilation

Optimizer: Adam

Loss Function: Categorical Crossentropy

Metrics: Accuracy
