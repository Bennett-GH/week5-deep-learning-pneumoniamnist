# Week 5 Deep Learning Assignment: PneumoniaMNIST

This project uses a convolutional neural network to classify PneumoniaMNIST chest X-ray images as either normal or pneumonia.

The notebook was completed in Google Colab using PyTorch and MedMNIST.

## Dataset

PneumoniaMNIST is a binary classification dataset from MedMNIST.

Labels:
- 0 = normal
- 1 = pneumonia

## Model

The model is a simple CNN with two convolutional blocks, max pooling, dropout, and a final two-class output layer.

## Results

The final test accuracy was approximately 86.9%.

The model had high sensitivity for pneumonia detection but lower specificity for normal cases, meaning it detected most pneumonia cases but also produced some false positives.

## Assignment Requirements Covered

- CNN model applied to PneumoniaMNIST
- Training, validation, and test splits used
- Model trained and evaluated in Google Colab
- GitHub repository created
- Branch created for model improvement
- Pull request used to merge branch
- Git history and revert process demonstrated
