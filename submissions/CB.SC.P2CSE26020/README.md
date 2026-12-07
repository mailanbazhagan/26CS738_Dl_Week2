# Lab 02 -- Understanding Learning Through Mathematical Models

## Course Details

-   **Course Code:** 26CS738 -- Deep Learning
-   **Institution:** Amrita Vishwa Vidyapeetham, Coimbatore
-   **Student Name:** Nandana K
-   **Roll Number:** CB.SC.P2CSE26020

## Aim

To investigate the mathematical foundations of learning by developing
and experimenting with a simple linear model, quantifying prediction
error, and understanding how model parameters can be adjusted to improve
predictions.

## Dataset

A small synthetic dataset is used to study the relationship between the
number of hours a student studies and the examination score.

-   **Input feature:** Hours studied
-   **Target variable:** Exam score
-   **Number of observations:** 10

## Tasks Implemented

1.  **Understand the Dataset:** Created the dataset, inspected its
    dimensions, data types, ranges and missing values, and plotted the
    relationship between study hours and exam scores.
2.  **Investigate a Linear Model:** Implemented the model `ŷ = wx + b`
    and compared prediction lines using different weight and bias
    values.
3.  **Quantify Prediction Error:** Calculated predicted values,
    residuals, squared errors and Mean Squared Error (MSE).
4.  **Visualise the Loss Function:** Studied how MSE changes when
    varying the weight and bias, and generated a contour plot.
5.  **Explore Parameter Optimisation:** Implemented gradient descent and
    compared the loss reduction for learning rates of 0.001 and 0.01.
6.  **Connect the Linear Model to an Artificial Neuron:** Calculated
    weighted sums for different input and parameter combinations and
    applied the sigmoid activation function.

## Tools and Libraries

-   Python
-   Google Colab
-   NumPy
-   Pandas
-   Matplotlib

## Key Observations

-   The dataset shows a positive relationship between study hours and
    examination scores.
-   Weight controls the slope of the linear prediction line, while bias
    shifts the line vertically.
-   Residuals represent the differences between actual and predicted
    values.
-   MSE provides a measure of the average squared prediction error.
-   The loss visualisations show how changing weight and bias affects
    model error.
-   Gradient descent updates the model parameters iteratively to reduce
    the loss.
-   The sigmoid function transforms a weighted sum into an output
    between 0 and 1.

## How to Run

1.  Open `Lab_02.ipynb` in Google Colab.
2.  Run the notebook cells in order, starting from the top.
3.  Check that the code outputs and plots are displayed.

## Files

-   `Lab_02.ipynb` -- Notebook containing the implementation,
    experiments, visualisations, observations and discussion answers.
-   `README.md` -- Description of the laboratory implementation and key
    observations.

## AI Assistance Disclosure

ChatGPT was used as a supporting tool for understanding concepts and
mathematical formulas, getting guidance on Python implementation and
debugging, and structuring observations and discussion answers.

The Python cells were executed in Google Colab. The dataset details,
plots, calculations, gradient descent outputs and sigmoid results were
reviewed as part of the experiment.
