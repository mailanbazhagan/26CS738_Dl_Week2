# Lab 02 – Understanding Learning Through Mathematical Models

**Course:** 26CS738 – Deep Learning  
**Programme:** M.Tech. Computer Science and Engineering  
**Student Name:** Gundarapu Jaideep Chowdary  
**University Roll Number:** CB.SC.P2CSE26007

## 1. Objective

The objective of this laboratory exercise is to understand the mathematical foundations of machine learning. The experiments focus on how a linear model makes predictions, how prediction errors are measured, and how model parameters can be adjusted to reduce the error.

## 2. Implementation

The experiments were implemented using Python in a Jupyter Notebook.

The following libraries were used:

- NumPy – Numerical computations.
- Pandas – Dataset creation and data analysis.
- Matplotlib – Data visualisation and plotting.

A small numerical dataset containing study hours and examination scores was constructed for the regression experiments.

The notebook covers the following tasks:

1. **Understanding the Dataset:** Created and inspected a numerical dataset, identified input and target variables, and visualised their relationship.
2. **Investigating a Linear Model:** Implemented the linear equation `ŷ = wx + b` and experimented with different weight and bias values.
3. **Quantifying Prediction Error:** Calculated predictions, residuals, squared errors, and Mean Squared Error (MSE) for different parameter combinations.
4. **Visualising the Loss Function:** Examined how MSE changes with weight and bias using loss plots and a contour plot.
5. **Exploring Parameter Optimisation:** Implemented gradient descent and experimented with different learning rates to observe changes in loss over successive iterations.
6. **Connecting the Linear Model to an Artificial Neuron:** Calculated weighted sums for different input and parameter combinations and applied the sigmoid activation function.

## 3. Key Observations

- The dataset showed a positive relationship between study hours and examination scores.
- Changing the weight affected the slope of the prediction line, while changing the bias shifted its vertical position.
- MSE helped compare different parameter combinations and identify the lowest error among those tested.
- The loss visualisations demonstrated how prediction error changes with model parameters.
- Gradient descent showed that the learning rate affects the speed and stability of optimisation. A very small learning rate resulted in slower convergence, while a large learning rate caused unstable updates in the experiment.
- The artificial neuron experiment demonstrated how inputs, weights, and bias are combined to calculate a weighted sum, which is then passed through the sigmoid activation function.

## 4. Experimental Analysis

The notebook also includes answers to the nine experimental analysis and discussion questions provided in the laboratory instructions. These answers are based on the concepts and observations from the experiments.

## 5. Use of AI Coding Assistants

AI assistance was used to support the understanding of mathematical concepts, structure parts of the notebook, develop and debug code, and interpret experimental results.

The generated code and explanations were reviewed and tested as part of the implementation. I am responsible for understanding the submitted work and its results.

## 6. Declaration

I confirm that this is my individual laboratory submission. I have reviewed the implementation and can explain the mathematical concepts, code, experiments, and observations included in the notebook.
