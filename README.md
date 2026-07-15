# ANN-Based Optimization of Wageningen B-Series Propellers

This project develops an artificial neural network surrogate model for predicting and optimizing the hydrodynamic performance of Wageningen B-series marine propellers.

## Project Overview

The original Wageningen polynomial equations are used to generate a dataset containing the following input variables:

- Advance ratio \(J\)
- Pitch ratio \(P/D\)
- Expanded area ratio \(A_E/A_0\)
- Number of blades \(Z\)

The target outputs are:

- Thrust coefficient \(K_T\)
- Torque coefficient \(K_Q\)

The open-water efficiency is calculated as:

\[
\eta = \frac{J K_T}{2\pi K_Q}
\]

## Dataset

A total of 200,000 operating points were generated using:

- 100 values of \(J\)
- 100 values of \(P/D\)
- 5 values of \(A_E/A_0\)
- 4 values of \(Z\)

After removing physically invalid operating points, 138,823 samples remained.

## Artificial Neural Network

The ANN architecture is:

```text
4 → 100 → 100 → 2

Training configuration:

Framework: PyTorch
Activation function: ReLU
Loss function: Mean Squared Error
Optimizer: Adam
Learning rate: 0.001
Epochs: 1500
Train/test split: 80/20
Feature scaling: StandardScaler
Optimization Problems
Optimization Problem I

For a fixed propeller diameter, the method determines:

equilibrium advance ratio
maximum open-water efficiency
corresponding optimal engine speed
Optimization Problem II

For prescribed operating conditions, the method determines:

diameter satisfying thrust equilibrium
efficiency for each pitch ratio
optimal propeller diameter

Brent's root-finding method is used to solve the nonlinear thrust equilibrium equation.

Main Results
R
2
>0.9998 for both K
T
	​

 and K
Q
	​

ANN and Wageningen optimum efficiency differed by approximately 0.84%
Optimal diameter was successfully determined using the ANN and Brent's method
Main Notebook

All dataset generation, preprocessing, ANN training, validation, and optimization code is contained in:

generate_dataset.ipynb
Author

Dushyanth Varma Kalidindi
M.Sc. Computational Science and Engineering
University of Rostock


---
