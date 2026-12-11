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

Moonlight Records has promised an artist a £100,000 bonus in 3 years. To cover it, they buy two investments, paying out in 2 and 4 years. How much should each pay so they're Redington immune? Interest is 4%, continuously compounded.

**Zero order: match the PVs.** Let $X$ and $Y$ be the PVs of the 2-year and 4-year investments.

$$
V_L = 100{,}000 e^{-0.04 \times 3} = \text{£}88{,}692.04 = X + Y
$$

**First order: match the durations.** The liability is one payment at year 3, so $\tau_L = 3$:

```math
\begin{aligned}
\tau_A = \frac{2X + 4Y}{X + Y} &= 3 \\
2X + 4Y &= 3X + 3Y \\
Y &= X
\end{aligned}
```

- $X = Y$: put the same amount of today's money into each investment.

So $X = Y = \text{£}44{,}346.02$. Growing these forward gives the payouts:

```math
\begin{aligned}
\text{2-year investment: } &\quad 44{,}346.02 e^{0.04 \times 2} = \text{£}48{,}039.47 \\
\text{4-year investment: } &\quad 44{,}346.02 e^{0.04 \times 4} = \text{£}52{,}040.54
\end{aligned}
```
**Second order: compare convexities.** With continuous compounding, convexity is the weighted average of $t^2$:

```math
\begin{aligned}
c_L &= 3^2 = 9 \\
c_A &= \frac{4X + 16Y}{X + Y} = \frac{20X}{2X} = 10
\end{aligned}
```

**Conclusion:**
- $c_A > c_L$, so all 3 conditions have been met and Moonlight Records is Redington immune.
- The assets are spread out around 3 years, while the liability is a single payment in 3 years so the assets are more convex.
- A small change in rates, up or down, won't leave Moonlight Records worse off.

## Solved exercises

### Exercise 3.2 (from Exercise Sheet 3)

**Question:** The nominal interest rate is 4%, continuously compounded. Compute the present value, duration, effective duration and convexity of:

(a) an investment paying £1,000 at the end of year 2 and £500 at the end of year 3;

(b) a liability requiring payments of £1,500 at the end of years 3 and 4.

**Solution:** With continuous compounding $D(t) = e^{-0.04t}$, and the effective duration equals the duration, $\nu = \tau$.

**(a) Investment:**

```math
\begin{aligned}
V &= 1000e^{-0.08} + 500e^{-0.12} = \text{£}1{,}366.58 \\
\tau = \nu &= \frac{2(1000e^{-0.08}) + 3(500e^{-0.12})}{V} = 2.32 \text{ years} \\
c &= \frac{2^2(1000e^{-0.08}) + 3^2(500e^{-0.12})}{V} = 5.62
\end{aligned}
```

**(b) Liability:**

```math
\begin{aligned}
V &= 1500e^{-0.12} + 1500e^{-0.16} = \text{£}2{,}608.60 \\
\tau = \nu &= \frac{3(1500e^{-0.12}) + 4(1500e^{-0.16})}{V} = 3.49 \text{ years} \\
c &= \frac{3^2(1500e^{-0.12}) + 4^2(1500e^{-0.16})}{V} = 12.43
\end{aligned}
```

**Conclusion:**
- The liability's payments come later, so it has a longer duration and higher convexity.
- If these were your assets and liabilities, they wouldn't be immunised: the PVs don't match and neither do their durations.



## Spreadsheet








