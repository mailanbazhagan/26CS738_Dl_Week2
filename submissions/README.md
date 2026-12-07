# Week 2 Deep Learning Laboratory – Lab 02

**Student:** Srinivas M.  
**Roll Number:** CB.SC.P2CSE26017  
**Course:** 26CS738 – Deep Learning  
**Exercise:** Understanding Learning Through Mathematical Models

## Implementation
This notebook uses a small illustrative dataset relating study hours to marks. It implements the linear model `ŷ = wx + b`, generates predictions, calculates residuals and squared errors, and evaluates Mean Squared Error (MSE) for several parameter combinations.

## Experiments completed
- Inspected and visualised the dataset.
- Compared prediction lines for different weights and biases.
- Calculated predictions, residuals, squared errors, and MSE.
- Visualised MSE while varying weight, bias, and both parameters together.
- Performed gradient-descent updates and compared learning rates over 100 iterations.
- Calculated weighted sums and sigmoid outputs for a two-input artificial neuron.
- Answered all nine experimental analysis and discussion questions.

## Key observations
- The dataset follows the illustrative relationship `Marks = 10 × Study_hours + 5`.
- The lowest MSE is 0 at `w = 10` and `b = 5`.
- Weight controls the slope of the prediction line, while bias shifts it vertically.
- The learning rate controls the size of gradient-descent updates; its effect depends on the selected value.
- An artificial neuron forms a weighted sum of inputs, adds a bias, and applies an activation function such as sigmoid.

## AI assistance disclosure
An AI coding assistant was used to help review the notebook against the laboratory instructions, clarify mathematical explanations, check example calculations, and organise missing discussion content. The student is responsible for understanding and validating the submitted implementation and outputs. The notebook cells should be reviewed and rerun in the submission environment before creating the pull request.
