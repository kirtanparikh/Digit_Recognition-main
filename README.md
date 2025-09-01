# Digit Recognition using Spatial Transformer Networks

A PyTorch implementation comparing CNN with Spatial Transformer Networks (STN) against a baseline CNN for robust digit recognition on the AffNIST dataset.

## Overview

This project demonstrates the effectiveness of Spatial Transformer Networks in handling geometric transformations in digit recognition tasks. The implementation includes:

- **STN-CNN Model**: CNN enhanced with Spatial Transformer Networks for invariant feature learning
- **Baseline CNN**: Standard convolutional neural network for comparison
- **AffNIST Dataset**: Affine-transformed MNIST digits for robust evaluation

## Features

- PyTorch implementation with GPU support
- Batch normalization and regularization techniques
- Comprehensive training loop with validation monitoring
- Performance comparison and visualization
- Model weights persistence

## Requirements

- Python 3.x
- PyTorch
- NumPy
- Pandas
- Scikit-learn
- Matplotlib
- SciPy
- tqdm

## Usage

Run the Jupyter notebook `digit-recognisation.ipynb` to:

1. Load and preprocess the AffNIST dataset
2. Train both STN-CNN and baseline CNN models
3. Compare performance metrics and visualizations
4. Save trained model weights

## Results

The STN-CNN model demonstrates improved robustness to geometric transformations compared to the baseline CNN, making it particularly effective for handling affine-transformed digit images.
