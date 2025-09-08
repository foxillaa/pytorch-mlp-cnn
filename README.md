# PyTorch MLP & CNN

This repository contains implementations of Multi-Layer Perceptron (MLP) and Convolutional Neural Network (CNN) models using PyTorch. It is intended for educational purposes, experimenting with basic neural network architectures, and training on image datasets such as MNIST or CIFAR-10.

## Features

- Fully connected MLP model for simple classification tasks.
- CNN model for image classification with multiple convolutional and pooling layers.
- Training scripts with configurable hyperparameters.
- Evaluation scripts to calculate accuracy on test datasets.
- Simple and clean PyTorch code structure for learning and experimentation.

## Requirements

- Python 3.8+
- PyTorch 2.x
- torchvision
- matplotlib
- numpy

Install dependencies with:

pip install torch torchvision matplotlib numpy

## Project Structure

pytorch-mlp-cnn/
├── models/
│   ├── mlp.py
│   └── cnn.py
├── data/
├── train_mlp.py
├── train_cnn.py
├── test.py
└── README.md

## Usage

### Training MLP

python train_mlp.py --epochs 20 --batch_size 64 --lr 0.01

### Training CNN

python train_cnn.py --epochs 20 --batch_size 64 --lr 0.001

### Testing

python test.py --model_path path/to/saved_model.pth

## Results

- MLP achieves ~97% accuracy on MNIST.
- CNN achieves ~75-80% accuracy on CIFAR-10.

## Contributing

Contributions welcome: add datasets, experiment with architectures, add regularization or augmentation, improve documentation.

## License

MIT License
