# Effect of Batch Size on Neural Network Training Dynamics and Generalisation

This repository contains my machine learning tutorial on how batch size affects the training behaviour of neural networks.

## Overview

In this project, I focused on understanding how batch size influences the way a neural network learns. Although batch size may look like a simple parameter, it actually has a strong impact on optimisation, convergence and generalisation.

The main aim of this tutorial is to show how changing batch size can affect:
- training loss
- validation accuracy
- stability of learning
- model performance on unseen data

## Experiment Setup

To study this, I used:
- Dataset: MNIST (handwritten digits)
- Model: Convolutional Neural Network (CNN)
- Optimiser: Adam
- Learning rate: 0.001
- Batch sizes: 16, 32, 64, 128
- Epochs: 5

All other parameters were kept the same so that the effect of batch size could be clearly observed.

## Results

From the experiment, I observed that:
- Smaller batch sizes produce more fluctuation in training loss
- Larger batch sizes lead to smoother training
- Moderate batch sizes tend to give better validation accuracy

This shows that batch size is not only about efficiency, but also affects how well the model generalises.

## Files in this Repository

- `Batch_Size_Training_Dynamics_Sindhu_Gangula.ipynb` → main notebook
- `Batch_Size_Training_Dynamics_and_Generalisation.pdf` → tutorial report
- `training_loss_different_batch_sizes.png` → training loss plot
- `validation_accuracy_different_batch_sizes.png` → validation accuracy plot
- `batch_size_results.csv` → results table

## How to Run

1. Open the notebook in Google Colab or Jupyter Notebook  
2. Run all cells step by step  
3. The plots and results will be generated automatically  

## References

- https://arxiv.org/abs/1609.04836  
- https://arxiv.org/abs/1710.06451  
- https://arxiv.org/abs/1804.07612  
- https://arxiv.org/abs/1705.08741  
- https://www.deeplearningbook.org  
- https://arxiv.org/abs/1611.03530  

## Note

This work is part of a machine learning tutorial assignment and is intended for educational purposes.
