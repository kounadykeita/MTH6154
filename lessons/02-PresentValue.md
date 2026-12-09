# 2. Present Value

[Back to contents](../README.md)

## Summary

### What is present value (PV)?
$PV$ is what $\text{£}V$ received $i$ years in the future is worth today. Essentially, it's week 1 in reverse.

$$
PV(V) = \frac{V}{(1+r)^i} = (1+r)^{-i}V
$$

- Replacing $V$ by its $PV$ is called discounting.

If the interest is compounded $n$ times a year, your formula becomes:

$$
PV(V) = \left(1+\frac{r}{n}\right)^{-ni}V
$$

### Cash-flow streams
You can generalise the idea of present value to a cash flow stream, which is several payments at different times.

- Its PV is the sum of the PVs of each payment:

$$
PV(\mathbf{a}) = \sum_{i=1}^{n} \frac{a_i}{(1+r)^i}
$$

### Discount factors
The discount factor to $T$ years $D(T)$, is the $PV$ of a payment of 1 unit of cash in $T$ years' time.

| Compounding | Discount factor $D(T)$ |
|---|---|
| Yearly | $\frac{1}{(1+r)^T}$ |
| $n$ times a year | $\frac{1}{(1+r_{\text{eff}})^T}$ |
| Continuous | $e^{-rT}$ |
| Variable rate $r(t)$ | $e^{-\bar{r}(T)T}$ |

### Perpetuities
A cash flow stream that goes on forever is in perpetuity. Even though we get paid forever, each payment in the future is worth a smaller fraction of today's money.

$$
PV = \frac{a}{r}
$$

### Loans and savings
The PV of your repayments must be equal to the loan amount, even though the raw repayments add up to more due to interest. We make the calculation easier by using a discount factor $\beta$ per period.

- Here is the formula for a monthly discount factor:

$$
\beta = \frac{1}{1+r/12}
$$

$$
PV = a\beta + a\beta^2 + \dots + a\beta^n = a\beta\frac{1-\beta^n}{1-\beta}
$$

### The internal rate of return (IRR)
The IRR is the effective interest rate that makes the $PV$ of the cash flow stream equal to the principal of the investment.

This is the $PV$ version of the rate of Return from [Week 1](01-InterestRates.md).

$$
f(r) = -P + \sum_{i=1}^{n} a_i(1+r)^{-t_i}
$$

- This shows how much value an investment adds or destroys by discounting expected future cash flows back to today's money and subtracting the principal.
- This is called the net present value $NPV$.
- $f(r)$ writes the exact $NPV$ as a function of the discount rate $r$.
- IRR is the value of $r$ where $f(r) = 0$.























