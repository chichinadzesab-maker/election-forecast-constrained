# Election polls that always add up to 100%

Fit a linear trend to each of three candidates' poll numbers separately, and the forecasts stop adding up: A + B + C drifts away from 100% as you extrapolate.

This forecaster fits the three trend lines **jointly** under the constraint that the shares sum to 100 on every day. For linear trends $a_k + b_k t$ that means

$$\sum_k a_k = 100, \qquad \sum_k b_k = 0,$$

so the constraint holds for *all* t, not just on the days that were polled.

## How

It minimises the total squared error with a Lagrange multiplier per constraint and solves the resulting **KKT system**, an 8 × 8 linear system (6 coefficients + 2 multipliers), in one `np.linalg.solve`:

$$
\begin{bmatrix} 2X^\top X \otimes I_3 & A^\top \\ A & 0 \end{bmatrix}
\begin{bmatrix} \beta \\ \lambda \end{bmatrix} =
\begin{bmatrix} 2X^\top y \\ (100,\,0) \end{bmatrix}
$$

The PyQt5 dashboard draws 50 surveys with both fits: unconstrained OLS per candidate, and the constrained one. For the chosen forecast day it shows both totals: the OLS one misses 100%, and the constrained one hits it exactly.

```bash
pip install -r requirements.txt
python election_forecast.py
```

The poll data is synthetic, generated for the exercise.
