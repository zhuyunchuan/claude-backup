# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is the companion code for "Deep Learning from Scratch" (O'Reilly Japan), a book that implements neural networks and deep learning from first principles using only NumPy. The code progressively builds from simple perceptrons to deep convolutional neural networks.

## Running Code

Navigate to a chapter directory and run Python scripts directly:

```bash
cd ch01
python man.py
```

Training examples typically follow this pattern:
```bash
cd ch05
python train_neuralnet.py
```

## Dependencies

- Python 3.x
- NumPy
- Matplotlib

## Architecture

The codebase is organized into three main components:

### `common/` - Core Infrastructure
- **functions.py**: Activation functions (sigmoid, relu, softmax), loss functions (cross-entropy, sum squared), and their gradients
- **layers.py**: Neural network layer implementations with forward/backward pass support:
  - `Relu`, `Sigmoid`, `Affine` (fully connected)
  - `SoftmaxWithLoss` (combined output layer)
  - `Dropout`, `BatchNormalization`
  - `Convolution`, `Pooling` (for CNNs)
- **optimizer.py**: Optimization algorithms (SGD, Momentum, Nesterov, AdaGrad, RMSprop, Adam)
- **gradient.py**: Numerical gradient computation
- **util.py**: Utilities including `im2col`/`col2im` for efficient convolution, `shuffle_dataset`
- **multi_layer_net.py**: Fully-connected multi-layer networks
- **multi_layer_net_extend.py**: Extended version with batch normalization, dropout, weight decay
- **trainer.py**: Training loop abstraction that handles mini-batch SGD, evaluation, and logging

### `dataset/` - Data Loading
- **mnist.py**: MNIST dataset loader. Downloads, caches, and provides normalized/flattened/one-hot variants via `load_mnist()`. Uses mirror at `ossci-datasets.s3.amazonaws.com` instead of the original yann.lecun.com

### `ch01/` through `ch08/` - Chapter Examples
Each chapter contains standalone scripts demonstrating concepts:
- ch01: Python basics, NumPy, matplotlib
- ch02: Perceptrons and logic gates (AND, NAND, OR, XOR)
- ch03: Neural networks, activation functions, MNIST inference
- ch04: Gradient computation, two-layer network training
- ch05: Backpropagation, computational graphs, layer implementations
- ch06: Training techniques (optimizers, weight init, batch norm, dropout, overfitting)
- ch07: Convolutional neural networks (ConvNet)
- ch08: Deep CNNs applied to MNIST

## Network Architecture Patterns

Networks follow a consistent pattern:
1. Parameters stored in `self.params` dict (e.g., `'W1'`, `'b1'`, `'W2'`, `'b2'`)
2. Layers stored in `OrderedDict` for ordered iteration
3. `predict(x)` performs forward pass through all layers
4. `loss(x, t)` computes loss via final layer
5. `accuracy(x, t)` returns classification accuracy
6. `gradient(x, t)` performs forward + backward to compute gradients

## Import Conventions

Scripts typically use:
```python
import sys, os
sys.path.append(os.pardir)  # Import from parent directory
```

This allows importing from `common/` and `dataset/` regardless of which chapter directory you're in.
