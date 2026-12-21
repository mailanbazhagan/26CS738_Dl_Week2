# Lab 02 – Understanding Learning Through Mathematical Models

**Course:** 26CS738 – Deep Learning  
**Student Roll Number:** CB.SC.P2CSE26022

## 1. Implementation

This laboratory exercise explores how mathematical models learn from data. A simple linear regression model was implemented using the equation `y_pred = w * x + b`, where weight and bias determine the predicted output.

The implementation includes dataset inspection and visualisation, prediction generation, residual calculation, and Mean Squared Error (MSE) to evaluate prediction errors. A two-input weighted-sum model was also explored to understand how multiple inputs contribute to a neuron's output.

## 2. Experiments

The following experiments were performed:

- Explored the dataset using basic statistical inspection and a scatter plot.
- Tested different weight and bias values to observe changes in predictions.
- Calculated residuals and MSE to compare model performance.
- Visualised the loss function by varying weight and bias values.
- Implemented gradient descent to optimise model parameters.
- Compared different learning rates and observed their effect on convergence.
- Explored a two-input weighted-sum model with a sigmoid activation function.

## 3. Key Observations

- Weight controls how strongly the input affects the prediction, while bias shifts the prediction.
- Residuals represent the difference between actual and predicted values.
- MSE provides a measure of the overall prediction error.
- Different weight and bias combinations produce different loss values.
- Gradient descent updates parameters iteratively to reduce the loss.
- The learning rate affects how quickly and effectively the model converges.
- A weighted sum followed by an activation function demonstrates the basic operation of an artificial neuron.

## 4. Use of AI Coding Assistants

AI coding assistance was used as guidance for coding and concept understanding. The implementation and explanations were reviewed and adapted as part of completing the laboratory exercise.

## 5. Conclusion

This exercise provided an introduction to how mathematical models learn through parameter selection and optimisation. It helped connect linear regression, loss functions, gradient descent, and weighted sums to the fundamental concepts used in deep learning.
