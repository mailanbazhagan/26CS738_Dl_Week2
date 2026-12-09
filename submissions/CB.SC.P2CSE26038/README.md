Lab Submission
Student Name: Mohammad Liyakat Ali
Roll Number: CB.SC.P2CSE26038
Lab Exercise: Lab 02 – Understanding Learning Through Mathematical Models

Summary of Work
In this laboratory, I explored how a simple machine learning model makes predictions, measures errors, and adjusts its parameters to improve its performance.
1. Dataset Understanding: Created a synthetic dataset relating study hours to examination scores and examined its characteristics using Pandas, descriptive statistics, and a scatter plot.
2. Linear Model: Implemented the equation ŷ = wx + b and plotted predictions using different weight and bias combinations to observe their effects on the prediction line.
3. Prediction Error and MSE: Calculated predicted scores, residuals, squared errors, and Mean Squared Error (MSE) to compare the performance of different parameter combinations.
4. Loss Visualisation: Plotted the loss against weight and bias values and created a contour plot to identify parameter combinations that produce lower prediction errors.
5. Gradient Descent: Implemented gradient descent and compared the loss curves for different learning rates to understand how iterative parameter updates reduce prediction error.
6. Artificial Neuron: Calculated the weighted sum of two inputs using weights and a bias, applied the sigmoid activation function, and plotted the sigmoid curve with the neuron examples marked.
Overall Observation: The experiments demonstrated how weight and bias influence linear predictions, how MSE measures prediction error, and how gradient descent adjusts model parameters to reduce loss. The artificial neuron experiment also illustrated how a weighted sum is transformed using an activation function.

Mathematical Understanding
1. Linear Model: A linear model predicts an output using ŷ = wx + b. The weight (w) controls the slope of the prediction line, while the bias (b) shifts the line vertically.
2. Prediction Error and MSE: A residual is the difference between the actual value and the predicted value. Mean Squared Error calculates the average of the squared residuals and provides a measure of model prediction error.
3. Loss Function: A loss function measures how far the model's predictions are from the actual values. By examining the loss for different weight and bias values, we can identify parameter combinations that produce lower errors.
4. Gradient Descent: Gradient descent updates the model parameters in the direction that reduces the loss. The learning rate controls the size of each update and affects the speed and stability of convergence.
5. Artificial Neuron: An artificial neuron multiplies its inputs by their corresponding weights, adds a bias, and applies an activation function. The sigmoid function
   transforms the weighted sum into an output between 0 and 1.

Files submitted:
- Lab_02.ipynb – Notebook containing the Python implementation, calculations, outputs, visualisations, observations, and experimental analysis.
- README.md – Summary of the laboratory work, mathematical understanding, Files Submitted, Submission Checklist, AI assistance, and declaration.

Submission Checklist
- [x] Notebook is uploaded in my designated roll-number folder.
- [x] Notebook cells have been executed and outputs are present.
- [x] Calculations and visualisations are included.
- [x] Experimental analysis questions have been attempted.
- [x] Mathematical observations and conclusions are documented.
- [x] I have completed a final consistency check and verified that the notebook executes successfully from beginning to end.
- [x] I have not modified another student's submission.

AI Assistance
I used ChatGPT to get a greater grasp/deapth of the concepts and debug code to make more efficient and understandable. 

Declaration
I confirm that I have reviewed the submitted implementation and understand the mathematical concepts, code, experiments, and results. I take responsibility for the submitted work and can explain the implementation and experimental observations during evaluation.