## Laboratory Submission

**Student Name:** Meghavarshini S A  
**University Roll Number:** CB.SC.P2CSE26018  
**Laboratory Exercise:** Lab 02 – Understanding Learning Through Mathematical Models

### Submission Checklist

- [x] Notebook is uploaded in my designated roll-number folder.
- [x] All notebook cells have been executed.
- [x] Outputs, calculations and visualisations are included.
- [x] Experimental challenges have been attempted.
- [x] Mathematical observations and conclusions are documented.
- [x] I have verified that my notebook executes successfully.
- [x] I have not modified another student's submission.

### Summary of Work

In this laboratory, I explored the mathematical foundations of machine learning using a simple linear model and a manually created dataset containing study hours and exam scores.

I created and inspected the dataset, used the linear model `ŷ = wx + b` to generate predictions, and investigated how changing the weight and bias affects the prediction line. I calculated residuals, squared errors, and Mean Squared Error (MSE) to evaluate prediction accuracy.

I visualised the loss function by plotting Weight vs MSE and Bias vs MSE graphs, and by creating a contour plot for different weight and bias combinations. I also implemented Gradient Descent using two learning rates (`0.0005` and `0.005`) and compared their loss reduction. Finally, I implemented an artificial neuron using a weighted sum and the sigmoid activation function, and tested it with three examples.

### Mathematical Understanding

- **Linear model and its parameters (weight and bias):** The linear model `ŷ = wx + b` generates a prediction from an input value. The weight (`w`) controls the slope of the prediction line, while the bias (`b`) shifts the line vertically.
- **Prediction error and Mean Squared Error:** A residual is the difference between an actual value and its predicted value. MSE is the average of the squared residuals and is used to measure the model's prediction error.
- **Parameter optimisation and Gradient Descent:** Gradient Descent updates the weight and bias in the direction that reduces the loss. The learning rate controls the size of each update. In this experiment, both tested learning rates reduced the loss, while `0.005` reduced it faster than `0.0005` in the plotted run.
- **Connection between a weighted-sum model and an artificial neuron:** An artificial neuron first calculates a weighted sum of its inputs and bias, then applies an activation function. In this laboratory, the sigmoid function converts the weighted sum into an output between 0 and 1.

### AI Assistance

AI coding assistants were used for learning support, understanding the mathematical concepts, guidance while writing and debugging code, and checking the interpretation of experimental results. I reviewed and executed the notebook cells and am responsible for understanding the submitted implementation, calculations, outputs, and observations.

### Declaration

I confirm that I understand the submitted implementation and can explain the mathematical concepts, code, experiments and results during evaluation.
