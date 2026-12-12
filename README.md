# Deep Learning

A collection of hands-on deep learning implementations using Python and PyTorch, exploring fundamental concepts of convolutional neural networks, image classification, and transfer learning.

This repository contains two notebooks covering different aspects of computer vision and deep learning.

## Notebooks

### 1. Convolution and CNN — `Convolution.ipynb`

Explores convolution and pooling operations from scratch using NumPy, followed by implementing and training a CNN using PyTorch.

**Topics covered:**
- 2D convolution using NumPy.
- Convolution kernels and feature maps.
- Horizontal and vertical edge detection.
- Image sharpening.
- Max pooling and average pooling.
- CNN architecture using PyTorch.
- Convolutional and fully connected layers.
- ReLU activation and dropout.
- Fashion-MNIST image classification.
- Model training and evaluation.

**Dataset:** Fashion-MNIST (10 clothing categories).

### 2. Transfer Learning — `TransferLearning.ipynb`

Demonstrates transfer learning using a pre-trained EfficientNet-B0 model for food image classification.

**Topics covered:**
- Dataset exploration and visualization.
- Image resizing and normalization.
- Data augmentation.
- Loading pre-trained EfficientNet-B0 weights.
- Freezing feature extraction layers.
- Replacing the classification head.
- Training using Cross-Entropy Loss and Adam optimizer.
- GPU acceleration using CUDA.
- Model evaluation and accuracy calculation.

**Dataset:** Pizza, Steak and Sushi (3 food categories).

## Technologies Used

- Python
- PyTorch
- Torchvision
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- PIL

## Learning Objectives

Through these notebooks, the repository explores:

- How convolution extracts meaningful features from images.
- How pooling reduces spatial dimensions.
- How CNNs learn hierarchical image representations.
- How pre-trained models can be adapted to new classification tasks.
- How to build, train, and evaluate deep learning models using PyTorch.
- How GPU acceleration supports deep learning workflows.

## Future Improvements

- Experiment with different CNN architectures.
- Compare training from scratch with transfer learning.
- Fine-tune pre-trained model layers.
- Explore additional image augmentation techniques.
- Evaluate models using confusion matrices and classification reports.

