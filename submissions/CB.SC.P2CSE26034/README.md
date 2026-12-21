# Lab 02 — Understanding Learning Through Mathematical Models

**Student:** Milan Johnson S  
**University Roll Number:** CB.SC.P2CSE26034  
**Course:** 26CS738 — Deep Learning  
**Programme:** M.Tech. CSE, Amrita School of Computing, Coimbatore

## Implementation
This notebook explores a one-feature linear regression model, y_hat = wx + b.
An eight-observation synthetic dataset of study hours and examination scores
was manually constructed for illustration; it contains no real student data.
The notebook inspects and plots the data, evaluates predictions from six
weight–bias combinations, calculates residuals and squared errors, and
compares MSE values.

## Experiments and observations
- The best of six manually selected combinations was w = 5.5, b = 35, with MSE
  2.125.
- Fixing the bias at 35 produced a weight-grid minimum at 5.60; fixing the
  weight at 5.5 produced a bias-grid minimum at 35.60.
- The joint loss contour and analytical least-squares calculation identified
  w = 5.416667, b = 36, with minimum MSE approximately 1.697917.
- Batch gradient descent from w = b = 0 was tested using learning rates
  0.001, 0.02 and 0.05. Rate 0.001 converged slowly; 0.02 reduced the MSE to
  1.697943 in 1000 updates; 0.05 diverged and was stopped at iteration 20.
- Four manual and programmatic weighted-sum/sigmoid examples demonstrate
  the role of input, weight, bias and nonlinear activation in a neuron.
- All nine experimental-analysis questions are addressed in the notebook.

The results describe in-sample fitting of a small synthetic dataset and do
not establish predictive performance for real students.

## Running the notebook
Open `Lab_02.ipynb` in Jupyter or Google Colab and run all cells in order.
For a local environment, install the dependencies if necessary:

```bash
pip install numpy pandas matplotlib jupyter
```

## AI assistance and verification
ChatGPT assisted in constructing the illustrative dataset, drafting code and
mathematical explanations, executing the notebook code, checking results,
and drafting this README. Verification assertions compare a manually
calculated MSE, the analytical optimum against NumPy least squares, the first
gradient descent update, convergence and divergence behaviour, and the four
neuron calculations. All checks passed during the assistant's Python/IPython
execution. The student should personally review the mathematical working,
restart the kernel, run all cells, and understand the results before submission.

## Files
- `Lab_02.ipynb` — completed notebook with mathematical working, executed code,
  tables, visualisations, experiment observations and discussion answers.
