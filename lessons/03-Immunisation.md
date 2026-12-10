# 3. Immunisation

[Back to contents](../README.md)

## Summary

### Why interest rates are a risk
A company may expect future payments or is expected to pay future payments. These payments could be exposed to fluctuations in the interest rates. So if they structure their cash flow stream in a way that minimises exposure to the fluctuation, it's called immunisation.

- Cash-flows coming in are positive and called assets.
- Cash-flows coming out are negative and called liabilities.
- The $PV$ of a cash flow stream depends on $r$ and decreases as $r$ rises:

$$
V(r) = \sum_{i=1}^{m} C_i D(t_i; r)
$$

### Duration
Duration quantifies the weighted (by the PV of its payment) average time it takes to get your money back from its cashflow.

$$
\tau = \frac{\sum_{i=1}^{m} t_i C_i D(t_i)}{V(r)}
$$

- Effective duration measures how fast the $PV$ falls as $r$ rises.

 $$
 \nu = -\frac{V'(r)}{V(r)}
 $$

 - If $r$ is compounded continuously then $\nu = \tau$, because $-V'(r) = \sum_{i=1}^{m} t_i C_i D(t_i)$.
 - Intuitively a longer duration means the money arrives later so is discounted more, so the PV falls more as rates rise.

### Convexity
Convexity uses $V''(r)$ to measure how curved $V(r)$ is. With continuous compounding, it's a weighted average of the squared times, so it's more sensitive to payments far in the future.

A cash flow stream that is more spread out has more convexity and vice versa.

$$
c = \frac{V''(r)}{V(r)} = \frac{\sum_{i=1}^{m} t_i^2 C_i e^{-rt_i}}{\sum_{i=1}^{m} C_i e^{-rt_i}} \quad \text{(continuous compounding)}
$$


### Redington immunisation
If $V_A(r_0)$ and $V_L(r_0)$ satisfy three consecutive conditions to minimise risk to $r$ fluctuations, then the cash flow stream is said to be Redington immune.

| Order | Condition | Meaning |
|---|---|---|
| Zero | $V_A(r_0) = V_L(r_0)$ | $PV$ of assets today = $PV$ of liabilities today, generally only holds at $r = r_0$. |
| First | $\tau_A = \tau_L$ | The durations of the cash flow streams corresponding to the assets and liabilities are equal, so a small change of rates moves both $PV$ equally. |
| Second | $c_A > c_L$ | The assets are more convex than the liabilities, so any small change of rate up or down, you will only gain. |

- If $\tau_A < \tau_L$ and rates rise then liabilities will fall more, so you're better off: if rates fall, you're worse off.
- Matching durations removes that risk.

### Real-world example: Silicon Valley Bank (2023)
SVB's assets were US Treasury bonds and its liabilities were customer deposits. The assets had a much longer duration than the liabilities, so SVB was not first-order immune.

When rates rose, the PV of both fell, but the assets fell more, so SVB was worse off.

Since customers were panicking they withdrew their deposits earlier than expected, so SVB had to sell the bonds at their lower value and the losses were realised.

## My example

## Solved exercises

## Spreadsheet








