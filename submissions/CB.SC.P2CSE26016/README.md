# Lab 02 – Understanding Learning Through Mathematical Models

**Course:** 26CS738 – Deep Learning

**Laboratory:** Week 2

**Student Name:** Mahalingam S

**University Roll Number:** CB.SC.P2CSE26016

## Overview
This submission investigates the mathematical foundations of supervised learning using a simple linear regression model. A constructed educational dataset relating study hours to an illustrative performance score is used.

## Implementation
The notebook `Lab_02.ipynb` includes:
1. Dataset construction, inspection, summary statistics and scatter plot.
2. Linear predictions for multiple weight and bias combinations.
3. Observation-wise predictions, residuals, squared errors and Mean Squared Error (MSE).
4. Loss visualisations for weight, bias, and joint weight-bias combinations.
5. Gradient descent experiments comparing multiple learning rates.
6. Three numerical examples of a two-input weighted sum followed by sigmoid.
7. Responses to all nine experimental analysis questions.

## Key observations
- The weight controls the slope of the prediction line, while the bias controls its vertical intercept.
- Residuals measure the difference between actual and predicted values.
- MSE provides a non-negative measure of prediction error and penalises larger errors more strongly.
- Loss plots help identify parameter values that give lower MSE within the tested range.
- Gradient descent updates model parameters iteratively; the learning rate affects the size and stability of updates.
- A basic artificial neuron computes a weighted sum plus bias and applies an activation function such as sigmoid.

## Dataset note
The dataset is constructed for educational experimentation and is not a real-world or externally collected student dataset.

## AI coding assistant disclosure
An AI coding assistant was used to support notebook structuring, code drafting, debugging guidance, and explanations.I'm the responsible for reviewing and validating the implementation, executing the notebook, understanding the mathematical reasoning, and ensuring that the submitted work reflects my own understanding.

## Files
- `Lab_02.ipynb` – completed laboratory notebook with executed code cells, outputs, plots, and written analysis.
- `README.md` – this submission description.
