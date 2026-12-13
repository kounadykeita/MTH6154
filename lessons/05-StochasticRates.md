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




## Solved exercises




## Spreadsheet
