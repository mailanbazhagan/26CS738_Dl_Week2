# Lab 02 – Understanding Learning Through Mathematical Models

**Name:** S Sasi Raj Madesh  
**Roll Number:** CB.SC.P2CSE26026  
**Course:** 26CS738 – Deep Learning  
**Programme:** M.Tech. Computer Science and Engineering

## 1. Implementation

The notebook uses 12 synthetic study-hour and assessment-mark observations generated using a linear rule with explicitly specified noise. The dataset is illustrative and does not represent real student data.

NumPy is used for mathematical calculations, pandas for presenting data in tables, and Matplotlib for generating six visualisations. Gradient descent is implemented directly using the analytical gradients of Mean Squared Error (MSE).

## 2. Experiments and Observations

- Dataset inspection found no missing values, duplicates or out-of-range observations.
- Five weight and bias combinations were investigated to understand their effects on the prediction line.
- The best manually tested parameter combination was weight 5 and bias 20, with an MSE of 6.1667.
- Individual parameter sweeps and a joint contour plot were used to visualise the loss function.
- The least-squares reference solution produced a weight of 4.8392, a bias of 21.0455 and a minimum MSE of 5.8584.
- Gradient descent was implemented with initial weight and bias values of zero for a maximum of 2,000 iterations.
- Four learning rates were investigated: 0.0001, 0.005, 0.01 and 0.025.
- The learning rate of 0.0001 resulted in slow convergence, while 0.01 approached the optimal solution. The learning rate of 0.025 caused divergence.
- Three manually calculated examples demonstrated weighted-sum computations and sigmoid activation.
- All nine experimental discussion questions were addressed in the notebook.

## 3. Running the Notebook

The following software and libraries are required:

- Python 3
- Jupyter Notebook
- NumPy
- pandas
- Matplotlib

Open `Lab_02.ipynb` and execute all cells sequentially. The notebook includes executed outputs, mathematical calculations, visualisations and explanations.

## 4. Personal Review and Reflection

This lab helped me understand how a machine learning model actually learns from data. Instead of just studying the formulas, I was able to see how changing the weight and bias affects predictions and the overall error.

Calculating residuals and MSE gave me a better understanding of how a model's performance is measured. The graphs made it easier to understand the relationship between model parameters and prediction error.

One of the most interesting parts of this experiment was gradient descent. Comparing different learning rates helped me understand why choosing the right learning rate is important. I observed that a small learning rate takes longer to reach the optimal solution, while a large learning rate can make the model unstable.

The artificial neuron experiment also helped me understand how weighted sums and activation functions are used in neural networks.

Although the dataset was small and artificially generated, it was useful for understanding the basic concepts without making the experiment too complicated.

Overall, this lab gave me a clearer understanding of how mathematical concepts are applied in machine learning and provided a good foundation for learning more advanced deep learning models.

## 5. AI Assistance

ChatGPT was used to assist with dataset construction, code implementation, mathematical explanations, visualisations and notebook execution.

## 6. Pre-submission Checklist

- [x] I have forked the correct Week 2 repository.
- [x] My files are inside `submissions/CB.SC.P2CSE26026/`.
- [x] My notebook is named `Lab_02.ipynb`.
- [x] All relevant notebook cells have been executed.
- [x] Required calculations and visualisations are included.
- [x] Experimental tasks and observations are documented.
- [x] The notebook executes successfully from beginning to end.
- [x] My student-level `README.md` is included.
- [x] My pull request contains only my own submission files.
- [x] I have completed the pull request description template.
