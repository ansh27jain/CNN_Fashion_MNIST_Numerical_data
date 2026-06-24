# Fashion MNIST Image Classification using CNN

## Overview

This project implements a Convolutional Neural Network (CNN) using TensorFlow and Keras to classify clothing images from the Fashion-MNIST dataset.

The dataset is provided in CSV format, where each row represents an image and its corresponding label. Each image consists of 784 numerical pixel values (28×28 grayscale image) and a class label ranging from 0 to 9.

The model is trained to recognize different categories of clothing and accessories such as T-shirts, trousers, dresses, bags, and shoes.

---

## Dataset

The Fashion-MNIST dataset contains grayscale images of size 28×28 pixels.

### Files

* `fashion-mnist_train.csv`
* `fashion-mnist_test.csv`

### Data Format

| Column              | Description                    |
| ------------------- | ------------------------------ |
| label               | Target class (0–9)             |
| pixel1 ... pixel784 | Pixel intensity values (0–255) |

Each row contains:

* 1 label column
* 784 pixel columns
* Total: 785 columns

### Classes

| Label | Class       |
| ----- | ----------- |
| 0     | T-shirt/top |
| 1     | Trouser     |
| 2     | Pullover    |
| 3     | Dress       |
| 4     | Coat        |
| 5     | Sandal      |
| 6     | Shirt       |
| 7     | Sneaker     |
| 8     | Bag         |
| 9     | Ankle Boot  |

---

## Data Preprocessing

The following preprocessing steps were performed:

1. Loaded training and testing CSV files using Pandas.
2. Separated features and labels.
3. Converted data into NumPy arrays.
4. Normalized pixel values from 0–255 to 0–1.
5. Reshaped images from:

```text
(784,)
```

to

```text
(28, 28, 1)
```

to make them compatible with CNN layers.

---

## CNN Architecture

```text
Input (28×28×1)
        ↓
Conv2D (32 filters, 3×3, ReLU)
        ↓
MaxPooling2D (2×2)
        ↓
Conv2D (64 filters, 3×3, ReLU)
        ↓
MaxPooling2D (2×2)
        ↓
Flatten
        ↓
Dense (128, ReLU)
        ↓
Dense (10, Softmax)
```

---

## Model Configuration

* Optimizer: Adam
* Loss Function: Sparse Categorical Crossentropy
* Metric: Accuracy
* Epochs: 10
* Batch Size: 32

---

## Results

### Training Performance

* Training Accuracy: ~95.6%
* Validation Accuracy: ~91%

### Test Performance

* Test Accuracy: 91.85%
* Test Loss: 0.2569

The model demonstrates strong performance on unseen Fashion-MNIST images and generalizes well to the test dataset.

---

## Technologies Used

* Python
* NumPy
* Pandas
* Matplotlib
* TensorFlow
* Keras
* Google Colab

---

## Project Structure

```text
├── fashion-mnist_train.csv
├── fashion-mnist_test.csv
├── Fashion_MNIST_CNN.ipynb
└── README.md
```

---

## Learning Outcomes

Through this project, I gained hands-on experience with:

* Image preprocessing
* Convolutional Neural Networks (CNNs)
* Convolution and pooling operations
* Feature extraction
* Softmax classification
* Model training and evaluation
* Deep learning workflows using TensorFlow and Keras

```
```
