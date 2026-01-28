# Driver Classification Using Telematics Features and Deep Neural Networks

This project implements traditional deep learning models for classifying driver behavior based on handcrafted telematics features extracted from GPS trajectory data. The approach follows the baseline methodology presented in the paper:

**Quad-Tree-Based Driver Classification Using Deep Learning for Mild Cognitive Impairment Detection**  
IEEE Access, 2025

## Overview
Traditional driver classification methods rely on summarizing raw GPS trajectories into interpretable motion-based features such as speed, direction, and distance traveled. These features are then used as input to deep learning classifiers, including simple neural networks and convolutional neural networks, to distinguish between normal and abnormal driving behavior.

This repository focuses on implementing and evaluating these traditional feature-based deep learning approaches.

## Feature Engineering
For each driving trip, the following telematics features are extracted:
- Speed and speed variability
- Direction (heading) and directional change
- Distance traveled
- Temporal statistics (mean, variance, extrema)

The extracted features are aggregated into fixed-length vectors representing individual trips or driving segments.

## Deep Learning Models
The following models are implemented:

### 1. Simple Neural Network (SNN)
- Fully connected (dense) layers
- ReLU activations
- Sigmoid or softmax output
- Used to model nonlinear relationships between telematics features and driver labels

### 2. Convolutional Neural Network (CNN)
- 1D or 2D convolutions applied to structured feature representations
- Captures local correlations among motion features
- Improves classification performance over shallow models

## Training and Evaluation
- Supervised learning with labeled driving data
- Binary classification (e.g., cognitively normal vs. impaired)
- Evaluation metrics include accuracy, precision, recall, and F1-score
- Baseline performance is compared against spatial representation learning approaches


