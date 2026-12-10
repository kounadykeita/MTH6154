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

$$
\beta = \frac{1}{1+r/n}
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

## My example
You're an up-and-coming artist with offers from two music labels, Moonlight Records and National Anthem Group. 

Both pay the same raw total, so which one is worth more today? 

The discount rate will be 4% (the Bank of England rate from [Week 1](01-InterestRates.md)).

| | Moonlight Records (A) | National Anthem Group (B) |
|---|---|---|
| Signing bonus today | £100,000 | £0 |
| Royalties at the end of each year, for 5 years | £20,000 | £40,000 |
| Raw total | £200,000 | £200,000 |

The royalties are paid once a year, so we'll use a yearly discount factor:

$$
\beta = \frac{1}{1.04}
$$

The bonus is paid immediately, so it isn't discounted; the royalties use the annuity formula from the summary.

$$
PV_A = 100{,}000 + 20{,}000 \beta \frac{1-\beta^5}{1-\beta} = \text{£}189{,}036.45
$$

$$
PV_B = 40{,}000 \beta \frac{1-\beta^5}{1-\beta} = \text{£}178{,}072.89
$$

- Moonlight Records wins by £10,964 in today's money, although both labels pay £200,000 in total.
- This is because the bonus is received immediately, thus it's not discounted and can be invested.
- National Anthem's money arrives later, so each payment is discounted more.

## Solved exercises

### Exercise 2.2 (from Exercise Sheet 2)

**Question:** After graduation you have two 3-year job offers. Company A pays £65,000, £75,000 and £115,000 at the end of years 1, 2 and 3. Company B pays a £15,000 signing bonus today, then £79,000 at the end of each year. Which is better if the interest rate is 3.75% compounded (i) annually, (ii) continuously?

**Solution:** Compare the present values using $PV = \sum D(t_i)\,a_i$.

**(i) Annually:** $\beta = \frac{1}{1.0375} \approx 0.9639$

```math
\begin{aligned}
PV_A &= 65{,}000\beta + 75{,}000\beta^2 + 115{,}000\beta^3 = \text{£}235{,}302.31 \\
PV_B &= 15{,}000 + 79{,}000\beta + 79{,}000\beta^2 + 79{,}000\beta^3 = \text{£}235{,}276.57
\end{aligned}
```

**(ii) Continuously:** $D(t) = e^{-0.0375t}$

```math
\begin{aligned}
PV_A &= 65{,}000e^{-0.0375} + 75{,}000e^{-0.075} + 115{,}000e^{-0.1125} = \text{£}234{,}952.09 \\
PV_B &=15{,}000 + 79{,}000\left(e^{-0.0375} + e^{-0.075} + e^{-0.1125}\right) = \text{£}234{,}978.28
\end{aligned}
```
**Conclusion:**
- Company A wins under (i) by £25.74, B wins under (ii) by £26.19.
- The continuous discounts affect every payment especially year 3, so A loses the most from the extra discounting.
- Company B pays the bonus immediately, which never gets affected by the discounts.

### Exercise 2.3 (from Exercise Sheet 2)

**Question:** You buy a car with a loan of £12,000, repaid in 36 equal monthly instalments, the first in a month's time. The interest rate is 6% compounded monthly. Calculate the monthly instalment.

**Solution:** The payments are monthly so we use a monthly discount factor:

$$
\beta = \frac{1}{1+ \frac{0.06}{12}} = \frac{1}{1.005}
$$

The present value of the repayments must equal the loan:

```math
\begin{aligned}
12{,}000 &= a\beta \frac{1-\beta^{36}}{1-\beta} \\
a &= \frac{12{,}000}{\beta \frac{1-\beta^{36}}{1-\beta}} = \text{£}365.06
\end{aligned}
```

**Conclusion:**
- The monthly repayment: £365.06.
- Total repayment: £365.06 x 36 = £13,142.16
- Total interest: £13,142.16 - £12,000 = £1,142.16.

## Spreadsheet

- My spreadsheet lets the user input different variables like loan amount, annual rate and years in the shaded cells.
- From the inputs, the monthly rate, discount factor $\beta$, total repayment and total interest are calculated.
- The last table shows the opening balance, interest, payment, principal repaid and closing balance for each month.
- I calculated the monthly repayment from my own formula from the summary and checked it against Excel's PMT function and they match.
- I have included a graph that shows the interest and principal, we can see that each payment stays the same but interest shrinks while principal repaid grows.
- I used formulas so that when the variables are changed the outputs are still correct, with sources noted for one of the inputs.
- I made sure that no negative loan amount can be entered, annual rate has to be between 0% and 100% and years can only be whole and between 1 and 3 years as the schedule has 36 rows.

[02-PresentValue.xlsx](../spreadsheets/02-PresentValue.xlsx)

![Week 2 spreadsheet](../images/02-PresentValue.png)


































