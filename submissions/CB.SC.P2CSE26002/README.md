# Lab 02 - Understanding Learning Through Mathematical Models

**Student Name:** Amrish Seenu R  
**Roll Number:** CB.SC.P2CSE26002  
**Course:** 26CS738 - Deep Learning

## About the Experiment

The main purpose of this lab is to understand how a mathematical model learns from data and improves its predictions by reducing errors. For this experiment, a small synthetic dataset containing ten observations of study hours and examination marks was created.

## Implementation

A simple linear model was implemented using different values of weight and bias. Predictions, residuals, squared errors and Mean Squared Error (MSE) were calculated to compare the performance of different parameter combinations.

Loss graphs were plotted to understand how changing the parameters affects the prediction error. Gradient descent was implemented with different learning rates. A few numerical examples using weighted sums and sigmoid activation were also included to understand the basic working of an artificial neuron.

## Observations

Among the five tested parameter combinations, a weight of 5 and a bias of 30 gave the lowest MSE of 2. Changing the weight affected the slope of the line, while changing the bias shifted the line upwards or downwards.

In the gradient descent experiment, a learning rate of 0.001 reduced the loss slowly, while 0.01 gave better results within the selected number of iterations. A learning rate of 0.03 caused the loss to increase instead of decreasing.

The dataset is synthetic and is mainly used to understand the mathematical concepts rather than predict actual student performance.

## Conclusion

This experiment helped me understand the importance of weight, bias, loss functions and learning rate in machine learning. It also helped me understand how basic mathematical operations are connected to the working of artificial neural networks.

## AI Assistance

ChatGPT was used to assist with Python coding, dataset preparation, mathematical concepts and refining the written explanations.

## Running the Notebook

Open `Lab_02.ipynb` using Jupyter Notebook or Google Colab and execute all the cells in order.

The Python libraries used in this experiment are:

- NumPy
- Pandas
- Matplotlib
