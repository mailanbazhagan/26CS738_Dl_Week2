# 26CS738 – Deep Learning | Week 2 Laboratory

## Understanding Learning Through Mathematical Models

**Student name:** M Geshta Berling  
**Roll number:** CB.SC.P2CSE26015  
**Programme:** M.Tech. Computer Science and Engineering  
**Course code:** 26CS738

## Files
- `Lab_02.ipynb` – Complete laboratory notebook with dataset inspection, linear-model experiments, prediction and residual calculations, MSE comparison, loss visualisations, gradient-descent experiments, artificial-neuron calculations, and written discussion.

## Dataset
The notebook uses a small synthetic dataset created for this exercise. The input feature represents illustrative study hours and the target represents an illustrative assessment score. It is not real student data.

## Implementation and experiments
The notebook:
1. Inspects the dataset, data types, ranges and missing values.
2. Implements the linear model `ŷ = wx + b` for several weight and bias combinations.
3. Calculates predictions, residuals, squared errors and Mean Squared Error.
4. Visualises loss while varying weight, bias, and both parameters.
5. Implements gradient descent and compares two learning rates.
6. Calculates weighted sums and sigmoid outputs for three artificial-neuron examples.
7. Answers the experimental analysis questions from the laboratory instructions.

## Key observations
- Weight controls the slope of the linear prediction line.
- Bias shifts the line vertically.
- MSE provides a numerical measure for comparing prediction errors.
- Loss plots help identify parameter values associated with lower error.
- The learning rate controls the size of gradient-descent updates.
- A basic artificial neuron computes a weighted sum plus bias, followed by an activation function.

## AI assistance disclosure
AI coding assistance was used to understand the laboratory instructions, clarify mathematical concepts and review Python syntax. I reviewed the implementation, calculations and outputs to understand the experiments and their results.

## Submission
This folder is intended for the student's individual submission through the Fork-and-Pull-Request workflow described in the instructor's repository README.
