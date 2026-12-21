# Lab 02 – Understanding Learning Through Mathematical Models

**Student:** Pragadeeswaran Dhanabalan
**Roll number:** CB.SC.P2CSE26023
**Course:** 26CS738 – Deep Learning (M.Tech. CSE)

## Summary of implementation
`Lab_02.ipynb` studies the linear model ŷ = wx + b on a small hours-studied vs exam-score dataset (8 points):
- identified the features, target, parameters and predictions;
- computed residuals and MSE by hand-style tables and by function;
- plotted MSE against w and b separately, then as a 3D surface and contour plot;
- derived the MSE gradients, verified them against finite differences, and implemented gradient descent;
- compared the result with the closed-form least-squares solution (w* ≈ 5.667, b* = 30.0, MSE* ≈ 1.167);
- related the model to an artificial neuron (identity and sigmoid activations).

## Experiments
- **Learning rate** (0.001 – 0.05): 0.001 converges very slowly; 0.02–0.03 converge well; 0.05 diverges.
- **Initialisation:** four different starting points reached the same minimum (convex loss).
- **Outlier:** changing one score cut the fitted slope from about 5.67 to 2.83, showing MSE's sensitivity.

## Key observations
1. w sets the slope and b shifts the line vertically.
2. The MSE surface is a convex bowl with an elongated valley, so w and b are correlated.
3. Gradient descent matches the closed-form solution; step size trades speed against stability.
4. A weighted sum plus bias is the core computation of a neuron.

## AI assistance disclosure
I used an AI assistant (Claude) to help draft the notebook structure and code. I ran every cell, checked the gradients numerically, compared results with the closed-form solution, and reviewed the interpretations so I can explain the mathematics and results in evaluation.
