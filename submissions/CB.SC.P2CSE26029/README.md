# Lab 02 – Understanding Learning Through Mathematical Models

**Student name:** Tanala Phanendra  
**University roll number:** CB.SC.P2CSE26029  
**Course:** 26CS738 – Deep Learning  
**Programme:** M.Tech. Computer Science and Engineering

## Objective
Explore linear prediction, prediction error, loss visualisation, gradient descent and the connection between a weighted sum and an artificial neuron.

## Implementation and experiments
- Constructed a synthetic regression dataset of eight study-hour and test-score observations using `42 + 6*x + noise` with fixed offsets.
- Compared five weight and bias combinations using the model `y_hat = w*x + b`.
- Calculated predictions, residuals, squared errors and MSE for all five combinations.
- Plotted the dataset, prediction lines, weight and bias loss curves, and the joint MSE contour.
- Implemented batch gradient descent from scratch with learning rates 0.001, 0.02 and 0.1; recorded loss histories for comparison.
- Calculated four weighted-sum and sigmoid examples manually and verified them with Python.
- Included observations and responses to all nine experimental discussion questions.

## Key observations
| Experiment | Result |
|---|---|
| Best of the five tested parameter pairs | w = 6, b = 42; MSE = 0.625 |
| Weight search (b = 42) | w ≈ 6.06 |
| Bias search (w = 6) | b ≈ 42.12 |
| Gradient descent (learning rate 0.02) | MSE decreased from 4182.625 to approximately 0.519345 after 1000 updates |
| Learning rate 0.001 | Slow convergence; final MSE ≈ 143.235 |
| Learning rate 0.1 | Divergence; stopped after 10 updates at the specified loss threshold |

Weight changes the slope of the prediction line, while bias shifts the line vertically. Squaring residuals prevents cancellation and penalises large errors. The loss landscape is convex for this linear regression problem. A suitable learning rate allows gradient descent to approach the minimum, and sigmoid transforms a neuron's weighted sum into an output between 0 and 1.

## Running the notebook
Requires Python 3, Jupyter, NumPy, pandas and Matplotlib. Install dependencies if needed:

```bash
pip install notebook numpy pandas matplotlib
```

Open `Lab_02.ipynb`, restart the kernel and run all cells. The included notebook contains executed outputs, tables and plots. No external dataset is required.

## AI assistance
ChatGPT provided substantial assistance generating the implementation, mathematical explanations, experiments, draft observations and this README. The notebook was executed and checked in the assistant's environment. Independent student review, rerunning and verification of the code and results are required before submission.
