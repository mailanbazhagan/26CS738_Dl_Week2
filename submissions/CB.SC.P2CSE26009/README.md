# Lab 02 – Understanding Learning Through Mathematical Models

**Name:** Kada Lekhya Manaswi
**Roll No:** CB.SC.P2CSE26009

## Dataset
Synthetic data generated in Python: 20 values of study hours (1–10) and exam marks = 8·x + 20 + Gaussian noise (std 5), with a fixed seed (42).

## Implementation
- Explored the dataset (types, ranges, missing values, scatter plot).
- Implemented the linear model ŷ = wx + b and plotted lines for 4 (w, b) pairs.
- Calculated predictions, residuals, squared errors and MSE.
- Plotted MSE vs w, MSE vs b, and a contour plot over both.
- Implemented gradient descent from scratch with 3 learning rates.
- Computed a two-input neuron's weighted sum and sigmoid output manually and in code.
- Answered all 9 discussion questions.

## Key Observations
- Among tested pairs, w=7, b=25 gave the lowest MSE (13.78).
- The loss is bowl-shaped with its minimum near w ≈ 7, b ≈ 25; different (w, b) pairs can give similar errors.
- Gradient descent with lr=0.01 converged to w ≈ 7.02, b ≈ 24.43 (MSE ≈ 13.7); lr=0.001 was too slow and lr=0.03 diverged.
- Bias shifts a neuron's output strongly: same inputs, b from −2 to −6 changed σ(z) from 0.88 to 0.12.

## AI Assistance
I used Claude (AI assistant) to help write the code step by step. I ran every cell myself, checked the neuron calculations by hand, and confirmed that gradient descent converged to the same minimum seen in the loss plots.