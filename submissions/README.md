# Lab 02 – Understanding Learning Through Mathematical Models

**Course Code:** 26CS738 – Deep Learning  
**Laboratory:** Week 2  
**Student Name:** Kanaladhi N 
**University Roll Number:CB.SC.P2CSE26010

## 1. Overview

This submission contains an individual implementation of the Week 2 Deep Learning laboratory exercise. The objective is to investigate how a simple linear model makes predictions, how prediction error is measured, and how model parameters can be adjusted to reduce that error.

## 2. Dataset

A small synthetic dataset was created for this exercise.

- **Input feature:** Hours studied
- **Target variable:** Illustrative exam score
- **Number of observations:** 12
- **Source:** Generated for this laboratory exercise; it is not real student data.

The dataset was inspected for its dimensions, data types, descriptive statistics, ranges, and missing values. A scatter plot was used to visualise the relationship between study hours and exam score.

## 3. Implementation and Experiments

The notebook includes the following tasks:

1. **Dataset understanding:** Loaded the numerical dataset and performed basic exploratory analysis.
2. **Linear model:** Implemented the model `y_hat = w*x + b` and compared prediction lines using different weight and bias values.
3. **Prediction error:** Calculated predictions, residuals, squared errors, and Mean Squared Error (MSE) for each tested parameter combination.
4. **Loss visualisation:** Plotted MSE against weight and bias values and created a contour plot to inspect the loss across combinations of both parameters.
5. **Gradient descent:** Implemented iterative updates for weight and bias and compared loss histories for multiple learning rates.
6. **Artificial neuron:** Calculated weighted sums for two inputs and applied the sigmoid activation function.

## 4. Key Observations

- The synthetic dataset shows a generally positive relationship between hours studied and the illustrative exam score.
- Weight controls the slope of the linear prediction line; bias shifts the line vertically.
- Residuals represent the difference between actual and predicted values.
- Squaring residuals prevents positive and negative errors from cancelling and gives larger errors a stronger penalty.
- MSE provides a numerical measure for comparing parameter combinations.
- Loss plots help identify parameter values or combinations that produce lower prediction error.
- Gradient descent updates model parameters iteratively. The learning rate affects the size and stability of these updates.
- An artificial neuron combines inputs using weights and bias, then applies an activation function such as sigmoid.

## 5. Files Included

- `Lab_02.ipynb` – Jupyter Notebook containing the implementation, executed outputs, plots, calculations, observations, and discussion answers.
- `README.md` – Description of the dataset, implementation, experiments, key observations, and AI assistance.

## 6. AI Coding Assistant Disclosure


ChatGPT was used for guidance for understanding the mathematical concepts.

## 7. How to Run

1. Open `Lab_02.ipynb` using Jupyter Notebook, JupyterLab, or Google Colab.
2. Ensure that Python, NumPy, pandas, and Matplotlib are available.
3. Run all notebook cells in order.
4. Review the generated tables, plots, and printed results.

---

**Before submitting:** Fill in your student name and university roll number. Confirm that the notebook runs successfully and that you can explain the implementation and results.
