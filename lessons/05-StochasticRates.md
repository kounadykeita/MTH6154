# 5. Stochastic interest rates

[Back to contents](../README.md)

## Summary

### Random interest rates

Up until now your interest rates have been deterministic. This week your interest rates are random/stochastic. 

The final value of a deposit is a random variable because interest rates are random so when you multiply your deposit by it, we won't know its final value. 

Instead we look at its expected value and variance.

```math
\mathbb{E}[P(1+R)] = P(1+\mathbb{E}[R])
```

### Be careful with non-linear functions

When you look at continuous interest rates: 

$$
\mathbb{E}[e^{R}] \neq e^{\mathbb{E}[R]}
$$

- Because this is a non-linear function/variable so you can't just switch the position of the $\mathbb{E}$. 
- Averaging first and then exponentiating won't get you the same result as doing the opposite.
- $e^{x}$ is a convex curve, so $\mathbb{E}[e^{R}]$ is always at least $e^{\mathbb{E}[R]}$.

### A deposit over n years

£$P$ grows over $n$ years with a random rate $R$ each year: 

- Each yearly rate is independent and identically distributed.
- Independence allows you to write the expected value of a product as the product of the expected values.
- $\mu$ = mean of the yearly rate and $\sigma^2$ = variance of the yearly rate
- $S_n$ = what £1 grows to after $n$ years.

$$
\mathbb{E}(PS_n) = P(1+\mu)^n
$$

$$
\text{Var}(PS_n) = P^2\left(\left((1+\mu)^2+\sigma^2\right)^n - (1+\mu)^{2n}\right)
$$

- We check if $\sigma^2 = 0$ for the variance formula, because if variance is 0 then there is no spread from the mean.
- Thus rates are not random and the final value is certain, it is deterministic.
- The formula then gives Var = 0, as it should.

### Log-normal interest rates

You use the log-normal distribution because it keeps the price above 0, so there are no negative prices.

If each $(1 + R)$ is log-normal, then the product over $n$ years is log-normal too, because the logs turn products into sums.

$$
S_n \sim \text{LogNormal}(n\mu, n\sigma^2)
$$

## My example

Back to Lana's Stove Tour from [Week 1](01-InterestRates.md): 

You save £116 for 4 years, but now the rate each year is stochastic: 3.7% or 6%, each with probability 0.5, independent each year. The ticket will cost £139.39.

**Mean and variance of the yearly rate:**

```math
\begin{aligned}
\mu = \mathbb{E}[R] &= 0.5(0.037) + 0.5(0.06) = 4.85\% \\
\mathbb{E}[R^2] &= 0.5(0.037^2) + 0.5(0.06^2) = 0.0024845 \\
\sigma^2 &= \mathbb{E}[R^2] - \mu^2 = 0.00013225
\end{aligned}
```

**Expected savings after 4 years:**

```math
\mathbb{E}(PS_4) = 116(1.0485)^4 = \text{£}140.19
```

- This is the same as Account B in Week 1, because the mean rate is the same 4.85%.

**How much could it vary?**

```math
\begin{aligned}
\text{Var}(PS_4) &= 116^2\left(\left(1.0485^2 + 0.00013225\right)^4 - 1.0485^8\right) = 9.46 \\
\text{SD} &= \sqrt{9.46} = \text{£}3.08
\end{aligned}
```

- On average you can afford it (£0.80 to spare), but the SD of £3.08 is almost 4 times bigger than £0.80, so the savings could easily end up below the ticket price.
- Unlike Week 1, where the rate was fixed and deterministic, it's affordable on average but not  guaranteed

## Solved exercises

### Exercise 5.1 (from Exercise Sheet 5)

**Question:** Next year's one-year interest rate is $R = 3\%$ with probability 0.3, or $3.5\%$ with probability 0.7. You deposit £P for that year. Find the final amount and its expected value if (a) $R$ is continuously compounded (growth factor $e^R$); (b) $R$ is an effective rate (growth factor $1 + R$).

**Solution:**

**(a)** The final amount is $Pe^{0.03}$ (probability 0.3) or $Pe^{0.035}$ (probability 0.7):

```math
\mathbb{E}(Pe^R) = P\left(0.3e^{0.03} + 0.7e^{0.035}\right) = 1.034070P
```

**(b)** The final amount is $1.03P$ (probability 0.3) or $1.035P$ (probability 0.7):

```math
\mathbb{E}(P(1+R)) = P\left(0.3 \times 1.03 + 0.7 \times 1.035\right) = 1.0335P
```

**Conclusion:** The two conventions give close but different answers, because they compound differently.

### Exercise 5.2 (from Exercise Sheet 5)

**Question:** With the same $R$, treated as a continuously compounded rate, find (a) $\mathbb{E}(R)$, (b) $e^{\mathbb{E}(R)}$, (c) $\mathbb{E}(e^R)$. (d) Should (b) and (c) be equal?

**Solution:**

```math
\begin{aligned}
\text{(a) } &\quad \mathbb{E}(R) = 0.3(0.03) + 0.7(0.035) = 0.0335 \\
\text{(b) } &\quad e^{\mathbb{E}(R)} = e^{0.0335} = 1.034067 \\
\text{(c) } &\quad \mathbb{E}(e^R) = 0.3e^{0.03} + 0.7e^{0.035} = 1.034070
\end{aligned}
```

**(d)** W're dealing with non-linear functions/variables, So the position of $\mathbb{E}$ matters. Averaging first and then exponentiating won't give you the same value as doing the opposite. $e^{x}$ is a convex curve, so $\mathbb{E}[e^{R}]$ is always at least $e^{\mathbb{E}[R]}$.

## Spreadsheet

- The user can change the inputs: Deposit (only positive values are valid) , Years (only whole numbers between 1 and 10 are valid), Low rate (only values between 0% and 100% are valid), High rate (only values between 0% and 100% are valid), Probability of high rate (only values between 0 and 1 are valid) and Ticket price (only positive values are valid).
- I then used the formulas in the summary to calculate $\mu$, $\mathbb{E}[R^2]$, $\sigma^2$ expected savings and SD of savings.
- In the third table I then showed the final savings, probability using excel's COMBIN formula and affordability using excel's IF formula.
- To check if my results were correct in my second table I made sure that the mean and SD calculated from the table matched the summary formulas.
- There is only 68.75% chance of affording the ticket, although the expected savings cover it.
- This shows that the expected value may suggest that we can afford it, but again because the interest rates are stochastic this may not hold.
- I then made a chart to show the probability of each possible savings outcome. The red bars are the ones you can't afford the ticket price at.
- Bar height = probability of that final amount. So the tallest one was £140.16 with a probability of 37.5%
- My chart only uses rows 18-22 so if a user changes the years to anything other than 4 then the chart won't show all the outcomes correctly.

[05-StochasticRates.xlsx](../spreadsheets/05-StochasticRates.xlsx)

![Week 5 spreadsheet](../images/05-StochasticRates.png)
