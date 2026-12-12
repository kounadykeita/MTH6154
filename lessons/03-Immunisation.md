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

### Exercise 3.5 (from Exercise Sheet 3)

**Question:** A company has assets paying £2m in year 1 and £14m in 2 years and liabilities of £9m due in 3 years and 4 years. The interest rate is 7.54%, compounded yearly.

(a) Verify that the PVs of the assets and liabilities are equal (to 3 s.f.).

(b) Estimate the durations. Is the company first-order immunised? What happens if rates change a bit?

(c) Find the profit or loss (as a PV) if the rate rises to 8%.

**Solution:** (all amounts in £ millions)

**(a)** With $\beta = \frac{1}{1.0754}$:

```math
\begin{aligned}
V_A &= 2\beta + 14\beta^2 = 13.97 \\
V_L &= 9\beta^3 + 9\beta^4 = 13.97
\end{aligned}
```

- As $V_A = V_L$, their PVs match so zero order immunisation has been met.

**(b)** Check if $\tau_A = \tau_L$.

- Assets pay at year 1 and year 2 so $1 < \tau_A < 2$.
- Liabilities pay at year 3 and year 4 so $3 < \tau_L < 4$.

So $\tau_A \neq \tau_L$. First order immunisation has not been met.

- Liabilities have a longer duration than assets $\tau_L > \tau_A$.
- So small change of rates don't move both PVs equally.
- If rates rise, both PVs fall but liabilities fall more than assets, so the company is better off.
- If rates fall, both PVs rise but liabilities rise more than assets, so the company is worse off.
- The company is betting on rates rising.

**(c)** With $\beta = \frac{1}{1.08}$:

```math
\begin{aligned}
V_A &= 2\beta + 14\beta^2 = 13.8546 \\
V_L &= 9\beta^3 + 9\beta^4 = 13.7598 \\
V_A - V_L &= 0.0948 \text{ million} = \text{£}94{,}800 \text{ profit}
\end{aligned}
```

**Conclusion:**  

 - The profit matches the prediction from (b).


## Spreadsheet

- My spreadsheet lets the user input different interest rates (only values between 0% and 100% are valid) and different cash flows in the shaded cells.
- The table below then uses data from my Moonlight Records example to calculate the discount factors, present values, durations and convexities needed to see if it's Redington immune.
- I then used IF formulas in Excel to show which orders hold and if all 3 hold, it shows that it's Redington immune.
- I then made another table on the right to show a graph of the net PV (assets - liabilities) at different interest rates. The curve is U-shaped and stays above zero on both sides, so Moonlight Records gains whichever way rates move, because $c_A > c_L$.
- At 4% the curve touches zero and is flat, because the PVs and durations match there.

[03-Immunisation.xlsx](../spreadsheets/03-Immunisation.xlsx)

![Week 3 spreadsheet](../images/03-Immunisation.png)




