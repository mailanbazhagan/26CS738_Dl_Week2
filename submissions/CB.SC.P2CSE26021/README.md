# Lab 02 – Understanding Learning Through Mathematical Models

## Course Information

- **Course:** 26CS738 – Deep Learning
- **Lab:** Week 2
- **Institution:** Amrita School of Computing, Amrita Vishwa Vidyapeetham, Coimbatore

## Overview

This lab explores the mathematical foundations of learning through simple models. It uses a study-hours and examination-marks dataset to understand how a linear model makes predictions, how prediction errors are measured, and how gradient descent updates model parameters.

The lab also introduces the basic computation performed by an artificial neuron, including the weighted sum and sigmoid activation function.

## Objectives

- Explore and visualise a simple dataset.
- Understand a linear prediction model of the form `ŷ = w*x + b`.
- Calculate residuals and Mean Squared Error (MSE).
- Visualise how weight and bias affect model predictions and loss.
- Implement gradient descent and examine the effect of learning rate.
- Calculate the weighted sum of an artificial neuron.
- Apply and visualise the sigmoid activation function.

## Tools and Libraries

The notebook uses Python and the following libraries:

- NumPy
- Pandas
- Matplotlib
- Jupyter Notebook / Google Colab

## Dataset

The experiments use a dataset relating **study hours** to **examination marks**.

The notebook explores the relationship between these two variables and uses a linear model to predict examination marks from study hours.

> Update this section if your notebook uses a different dataset or a specific external data source. State the source accurately.

## Experiments Performed

### 1. Data Exploration and Visualisation

The dataset is inspected and visualised using a scatter plot. The relationship between study hours and examination marks is examined, including the Pearson correlation coefficient if calculated in the notebook.

### 2. Linear Model and Predictions

A linear model is implemented using:

`ŷ = w*x + b`

Different values of weight and bias are used to observe how they affect the prediction line.

### 3. Residuals and Mean Squared Error

Residuals are calculated by comparing actual values with predicted values. Mean Squared Error is used to quantify the average squared prediction error.

### 4. Loss Visualisation

The effect of changing model parameters on the loss is explored through visualisations.

### 5. Gradient Descent

Gradient descent is implemented to update the weight and bias iteratively. Different learning rates are tested to observe their effect on convergence and final loss.

### 6. Artificial Neuron

The weighted sum of inputs is calculated using input values, weights, and bias. The sigmoid activation function is then applied to the weighted sum, and its behaviour is visualised.

## Key Observations

- The scatter plot helps reveal the relationship between study hours and examination marks.
- Weight controls the slope of the linear prediction line, while bias controls its vertical offset.
- Residuals represent the differences between actual and predicted values.
- MSE provides a numerical measure of prediction error.
- The learning rate affects how quickly gradient descent updates model parameters and approaches a low-loss solution.
- An artificial neuron combines its inputs using weights and bias before applying an activation function.
- The sigmoid function maps real-valued inputs to outputs between 0 and 1.

## How to Run the Notebook

1. Open `Lab_02.ipynb` in Google Colab or Jupyter Notebook.
2. Make sure the required Python libraries are available.
3. Run the notebook cells in order, from top to bottom.
4. Review the printed results, plots, and written observations.

## Submission Structure

Place the notebook and this README file inside your university roll-number folder under `submissions/`.

```text
26CS738_Dl_Week2/
└── submissions/
    └── CB.SC.P2CSE26021/
        ├── Lab_02.ipynb
        └── README.md
```
## AI Assistance Disclosure

AI assistance was used for learning support, conceptual explanations, implementation guidance, debugging, and improving the interpretation of experimental results.

The suggested material was reviewed and adapted while working on the notebook. The student is responsible for understanding the implementation, checking the outputs, and validating the final submission. This disclosure should be edited if it does not accurately describe the assistance used.

## Conclusion

This lab provides a practical introduction to learning through mathematical models. By implementing a linear model, measuring prediction error, applying gradient descent, and examining an artificial neuron, the experiments connect basic mathematical concepts with foundational ideas used in machine learning and deep learning.
