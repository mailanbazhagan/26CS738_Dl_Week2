# Lab 02: Understanding Learning Through Mathematical Models

**Course:** 26CS738 -- Deep Learning\
**Programme:** M.Tech. Computer Science and Engineering\
**Student:** Yuvraj Singh\
**Roll Number:** \[Enter your university roll number\]

## About this lab

This lab explores how a machine-learning model learns from numerical
data. I used a simple linear regression model to understand how weights
and bias affect predictions, how prediction errors are measured, and how
gradient descent updates model parameters to reduce the error.

The notebook uses a small, manually constructed dataset showing the
relationship between the number of hours studied and an exam score. The
data is synthetic and is included for learning and experimentation; it
is not taken from a real-world survey or external dataset.

## What I implemented

The notebook is organised around the six tasks in the laboratory
instructions:

1.  **Dataset exploration:** Created the dataset and examined its shape,
    data types, summary statistics, value ranges, and missing values. I
    also plotted the relationship between study hours and exam scores.
2.  **Linear model:** Implemented the model `ŷ = wx + b` and compared
    prediction lines using different weight and bias values.
3.  **Prediction error:** Calculated predicted values, residuals,
    squared errors, and Mean Squared Error (MSE) for the selected
    parameter combinations.
4.  **Loss visualisation:** Plotted MSE while varying the weight and
    bias separately, and used a contour plot to view the loss for
    different weight-bias combinations.
5.  **Gradient descent:** Implemented gradient descent and compared how
    different learning rates affect the loss over successive iterations.
6.  **Artificial neuron:** Worked through three numerical examples of a
    two-input weighted sum and applied the sigmoid function to each
    result.

The notebook also includes written responses to the nine questions in
the experimental analysis section.

## Key observations

-   The constructed dataset shows a positive relationship between study
    hours and exam scores.
-   The weight controls the slope of the prediction line, while the bias
    shifts the line vertically.
-   MSE provides a single value for comparing prediction errors.
    Squaring residuals prevents positive and negative errors from
    cancelling each other out and gives larger errors more influence.
-   The loss plots show that prediction error depends on the selected
    weight and bias. The lowest point in a plotted range represents the
    best parameter value or combination within that range.
-   Gradient descent updates the weight and bias in the direction that
    reduces the loss. A learning rate that is too small can make
    learning slow, while one that is too large can cause unstable
    updates.
-   An artificial neuron first combines its inputs using weights and a
    bias, then applies an activation function such as sigmoid.

## Files

-   `lab_02.ipynb` -- Jupyter Notebook containing the implementation,
    executed outputs, plots, calculations, observations, and discussion
    answers.
-   `README.md` -- This file, describing the work completed for the lab.

## How to run

1.  Make sure Python and Jupyter Notebook are installed.

2.  Install the required libraries if they are not already available:

    ``` bash
    pip install numpy pandas matplotlib notebook
    ```

3.  Open the notebook:

    ``` bash
    jupyter notebook lab_02.ipynb
    ```

4.  Run the cells from top to bottom to reproduce the calculations and
    plots.

## Use of AI assistance

I used an AI coding assistant as a support tool while organising the
notebook, drafting parts of the Python implementation, and clarifying
some of the mathematical concepts. I reviewed the generated material and
ran the notebook to check the calculations and outputs. The
implementation and results should be understood by me, and I am
responsible for explaining the code, equations, and observations during
evaluation.

------------------------------------------------------------------------

*This submission is prepared for the Week 2 laboratory exercise of
26CS738 -- Deep Learning.*
