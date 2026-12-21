# Lab 02 – Understanding Learning Through Mathematical Models

## Student Details

- **Student Name:** Kusuma Venkata Pavan Kumar Reddy Mollala
- **Roll Number:** CB.SC.P2CSE26019

## Course Details

- **Course Code:** 26CS738
- **Course Title:** Deep Learning
- **Programme:** M.Tech CSE
- **Semester:** II
- **Academic Year:** 2026–2027
- **Laboratory Exercise:** 02
- **Institution:** Amrita Vishwa Vidyapeetham
- **School:** Amrita School of Computing, Coimbatore

## 1. Aim

To investigate the mathematical foundations of learning by developing and experimenting with a simple linear model, quantifying prediction error, and understanding how model parameters can be adjusted to improve predictions.

## 2. Development Environment

The laboratory exercise was implemented using:

- Python 3
- Google Colab / Jupyter Notebook
- NumPy
- Pandas
- Matplotlib

## 3. Implementation Completed

A simple linear model was developed to investigate how model parameters influence predictions and prediction error.

The exercise uses a constructed numerical dataset containing 20 observations with the following attributes:

- **Input Feature:** Study_Hours
- **Target Variable:** Exam_Score

The dataset is synthetically generated using a fixed random seed with added random noise. It is intended for learning and experimentation and does not represent real student performance data.

### Tasks Implemented

**Task 1 – Understand the Dataset**

- Created a numerical dataset using NumPy and Pandas.
- Identified the input feature and target variable.
- Inspected the number of observations, data types and value ranges.
- Generated summary statistics and checked for missing values.
- Created a scatter plot to visualise the relationship between study hours and exam score.

**Task 2 – Investigate a Linear Model**

- Formulated the linear model using the equation `ŷ = wx + b`.
- Selected different combinations of weight and bias values.
- Generated predictions for the observations.
- Plotted the prediction lines along with the observed data points.
- Analysed how changing the weight affects the slope and how changing the bias shifts the prediction line.

**Task 3 – Quantify Prediction Error**

- Calculated predicted values for each observation.
- Calculated residuals using the difference between actual and predicted values.
- Computed the squared error for each observation.
- Calculated Mean Squared Error (MSE) for each parameter combination.
- Compared MSE values to identify the lowest-error combination among those tested.

**Task 4 – Visualise the Loss Function**

- Varied the weight while keeping the bias fixed.
- Plotted weight values against their corresponding MSE values.
- Varied the bias while keeping the weight fixed.
- Plotted bias values against their corresponding MSE values.
- Created a contour plot to visualise loss across combinations of weight and bias.

**Task 5 – Explore Parameter Optimisation**

- Implemented gradient descent to update the weight and bias iteratively.
- Experimented with learning rates of 0.001 and 0.01.
- Recorded the loss over successive iterations.
- Plotted and compared the loss histories.
- Examined how the learning rate affects the optimisation process.

**Task 6 – Connect the Linear Model to an Artificial Neuron**

- Implemented the weighted-sum expression using two inputs.
- Evaluated three different combinations of inputs, weights and bias.
- Applied the sigmoid activation function.
- Visualised the sigmoid function.
- Examined how changes in inputs, weights and bias affect the neuron output.

## 4. Hands-on Experiments

The following experiments were performed as part of the laboratory exercise:

**Experiment 1 – Comparing Weight and Bias Values**

Tested different weight and bias combinations to observe their effects on the prediction line and the resulting prediction error.

**Experiment 2 – Residual and MSE Calculation**

Calculated residuals and squared errors for individual observations and compared the MSE values obtained from the selected parameter combinations.

**Experiment 3 – Loss Function Visualisation**

Investigated the loss by varying weight and bias values separately and examining their combined effect through a contour plot.

**Experiment 4 – Gradient Descent Learning Rates**

Compared gradient descent using learning rates of 0.001 and 0.01 and observed how the loss changed over successive iterations.

**Experiment 5 – Artificial Neuron Calculation**

Calculated weighted sums and sigmoid outputs for three different input and parameter combinations to understand the computation performed by an artificial neuron.

## 5. Experimental Results

The experiments demonstrate the relationship between model parameters and prediction error.

- Different weight and bias combinations produced different prediction lines and MSE values.
- The weight-versus-loss and bias-versus-loss plots showed how changing one parameter affects the loss while the other parameter is fixed.
- The contour plot illustrated the loss across combinations of weight and bias.
- The gradient descent experiment recorded the change in MSE over successive iterations for the selected learning rates.
- The artificial-neuron experiment produced weighted-sum values and corresponding sigmoid outputs for the selected numerical examples.

The numerical results, tables and plots are available in the executed Jupyter Notebook. No classification accuracy is reported because this laboratory exercise investigates a regression model and its optimisation rather than a classification task.

## 6. Key Observations and Conclusions

- Study_Hours was used as the input feature and Exam_Score as the target variable.
- The weight controls the slope of the linear prediction line.
- The bias shifts the prediction line vertically.
- Residuals represent the difference between actual and predicted values.
- Squaring residuals prevents positive and negative errors from cancelling each other.
- Mean Squared Error provides a measure of average squared prediction error.
- Loss visualisations help identify parameter combinations that produce lower prediction error.
- Gradient descent updates model parameters iteratively in an attempt to minimise the loss.
- A very small learning rate can make optimisation slow, while an excessively large learning rate may overshoot the minimum or fail to converge.
- An artificial neuron calculates a weighted sum of its inputs, adds a bias and applies an activation function such as sigmoid.

The experiment demonstrated the basic mathematical learning process through prediction, error calculation, loss visualisation and parameter optimisation. It also established the connection between a simple linear model and the weighted-sum computation performed by an artificial neuron.

## 7. Reflection Questions

The nine experimental analysis questions from the laboratory instructions are addressed in the accompanying Jupyter Notebook.

The reflections cover:

1. Difference between an input feature, target variable, model parameter and prediction.
2. Effect of increasing or decreasing the weight.
3. Role of the bias.
4. Importance of a loss function when fitting a model.
5. Whether different combinations of weight and bias can produce similar prediction errors.
6. Meaning of a minimum in a loss-versus-parameter plot.
7. Effect of the learning rate on gradient descent.
8. Relevance of the weighted-sum operation to artificial neural networks.
9. Limitations of representing every relationship using a simple linear model.

## 8. AI Coding Assistant Disclosure

An AI coding assistant was used to support notebook structure, code development, programming explanations and debugging.

The suggested code was reviewed and executed. The following verification activities were performed:

1. Executed the notebook cells and checked the generated tables, numerical calculations and plots.
2. Reviewed the linear-model predictions, residuals, MSE calculations, loss visualisations and gradient-descent experiments.
3. Checked the weighted-sum calculations and sigmoid outputs for the artificial-neuron examples.

The implementation and outputs were reviewed to understand the underlying mathematical and deep learning concepts. The student is responsible for understanding and validating all submitted work.

## 9. Submission Files

- **Lab_02.ipynb** – Jupyter Notebook containing the dataset description, implementation, experiments, calculations, executed outputs, plots and responses to the experimental analysis questions.
- **README.md** – Documentation describing the implementation, experiments, key observations and conclusions.
