# Lab 02 – Understanding Learning Through Mathematical Models

**Course:** 26CS738 – Deep Learning
**Programme:** M.Tech. Computer Science and Engineering, Amrita School of Computing, Coimbatore
**Name:** Shrundan Reddy Govind
**Roll Number:** CB.SC.P2CSE26037

## Files
| File | Description |
|---|---|
| `Lab_02.ipynb` | Complete executed notebook (code, calculations, plots, explanations, Q1–Q9 answers) |
| `README.md` | This summary |

## Implementation summary
- **Dataset (Task 1):** synthetic data, 30 observations of *hours studied* (x) vs *exam score* (y), generated as `y = 20 + 5x + N(0, 4²)` with NumPy seed 42. Checked data types, ranges, missing values and outliers; scatter plot shows a clear positive linear trend (r ≈ 0.97).
- **Linear model (Task 2):** `ŷ = wx + b` with five (w, b) combinations plotted against the data to show that *w* changes the slope and *b* shifts the line vertically.
- **Error (Task 3):** predictions, residuals, squared errors and MSE computed for each combination; (w=5, b=20) had the lowest MSE (≈ 10.30) among those tested. A manual calculation for the first observation is included.
- **Loss visualisation (Task 4):** MSE vs w (b fixed), MSE vs b (w fixed), plus a contour plot and 3-D surface of MSE(w, b).
- **Gradient descent (Task 5):** analytic gradients derived and checked against finite differences; four learning rates (0.0005, 0.005, 0.02, 0.025) compared using loss curves and trajectories on the contour plot.
- **Neuron (Task 6):** four hand-calculated weighted sums `z = w1·x1 + w2·x2 + b` passed through the sigmoid, verified in code, with sensitivity experiments.

## Key observations
- The MSE of a linear model is a convex bowl with a single minimum; the least-squares solution is w* ≈ 4.93, b* ≈ 20.86 (MSE* ≈ 10.06), close to the true generating values (5, 20).
- Elongated, tilted contours show that w and b are correlated, so different (w, b) pairs (e.g. w=4.5 and w=5.5 with their best b) give similar errors.
- Learning rate: 0.0005 is stable but very slow (~15,600 iterations to get within 5% of the optimum); 0.005 needs ~1,560; 0.02 needs ~390 and oscillates; 0.025 diverges. This agrees with the theoretical stability limit η < 2/λ_max ≈ 0.0227.
- A weighted sum plus bias followed by an activation (sigmoid) is the computation of an artificial neuron.

## AI assistance disclosure
An AI assistant (Claude, by Anthropic) was used to help generate the starting structure and code of the notebook and this README. I reviewed the code, executed all cells, verified the results (analytic vs numerical gradients, manual vs coded neuron calculations, gradient-descent results vs the closed-form solution), and I can explain the mathematics, code and results during evaluation.
