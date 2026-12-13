# 6. Equities and derivatives

[Back to contents](../README.md)

## Summary

### Shares and derivatives

Equities and derivatives are different from fixed income securities because their cash flow is stochastic and not deterministic like fixed incomes. And instead, it depends on market fluctuations.

A derivative is a financial instrument, which means it's a contract between two or more parties. The value of this derivative is determined by the value of an underlying asset such as shares, bonds, and foreign exchange rates.

A share/stock is the unit of ownership in a company. They are traded on the stock market.

### Forward contracts

A forward contract is a private agreement between two parties where one party says that they want to sell this asset for this specific price and at a specific time. The buyer promises to buy it.

Commonly used for commodities, shares and currencies.

Unlike stocks, forward contracts cannot be bought. You can be brought into it, but they're not traded or exchanged on a public market and no money changes hands at the start.

$$
F = S(0)\,e^{rT}
$$

- If F were higher than that, you could borrow S(0), buy the share now, and agree to sell it forward at F. At time T you'd sell for F, repay S(0)e^(rT), and keep the difference risk-free.
- This is called arbitrage and to risk-free profit, we use the no-arbitrage principle (Week 4)[04-Bonds.md].

### Options

An option gives the buyer the right to buy a asset. It doesn't mean that they have to, but if they do decide to buy it, then they can buy it for a specific strike price. 

- In Europe it can only be used **on*** the expiry date.
- In America it can be used **at any time up to** expiry.

There are mainly 2 types of options

- **Call options:** The asset is bought at the strike price by the owner
- **Put options:** The asset is sold at the strike price by the owner.

$$
\text{Call payoff} = \max(S(T) - K,\ 0) \qquad \text{Put payoff} = \max(K - S(T),\ 0)
$$

### Put-call parity

Put-call parity lets you calculate the fourth value if you know any three $C$, $P$, $S(0)$ and $r$.

The formula must hold because otherwise there'd be a risk-free profit, which again comes from the no-arbitrage principle [Week 4](04-Bonds.md).

$$
C - P = S(0) - K e^{-rT}
$$

## My example

KMakeUp (from [Week 4](04-Bonds.md)) shares trade at £50. European call and put options have strike £55, expire in 1 year, and $r$ = 4% (continuous, the Bank of England rate). The call costs £3.20.

**Fair forward price:**

```math
F = S(0)e^{rT} = 50e^{0.04} = \text{£}52.04
```

**Put price from put-call parity:**

```math
P = C - S(0) + Ke^{-rT} = 3.20 - 50 + 55e^{-0.04} = \text{£}6.04
```

**Payoffs at expiry:**

| Share price at expiry | Call payoff | Put payoff |
|---|---|---|
| £45 | $\max(45-55,\,0) = \text{£}0$ | $\max(55-45,\,0) = \text{£}10$ |
| £65 | $\max(65-55,\,0) = \text{£}10$ | $\max(55-65,\,0) = \text{£}0$ |

**Conclusion:** the call pays off when the share rises above K, the put when it falls below; and profit = payoff-price paid, e.g. the call at £65 makes £6.80 profit.

## Solved exercises

### Exercise 6.4 (from Exercise Sheet 6)

**Question:** A stock trades at £12. European call and put options with maturity $T = 10$ and strike $K = 30$ cost £12.50 and £14.50. With continuous compounding, use put-call parity to find the interest rate.

**Solution:**

```math
\begin{aligned}
C - P &= S(0) - Ke^{-rT} \\
e^{-rT} &= \frac{P + S(0) - C}{K} \\
r &= \frac{\ln\left(\frac{P + S(0) - C}{K}\right)}{-T} = \frac{\ln\left(\frac{14.5 + 12 - 12.5}{30}\right)}{-10} = 7.62\%
\end{aligned}
```

**Conclusion:** knowing three of the values lets put-call parity give the fourth, here the interest rate.

### Exercise 6.2 (from Exercise Sheet 6)

**Question:** Write the payoff in terms of the share price at expiry $S(T)$ of (a) a European call with strike £40 to buy 3 shares; (b) a European put with strike £100 to sell 2 shares; (c) a forward contract to sell 2 shares at $F = 80$.

**Solution:**

```math
\begin{aligned}
\text{(a) } &\quad 3\max(S(T) - 40,\ 0) \\
\text{(b) } &\quad 2\max(100 - S(T),\ 0) \\
\text{(c) } &\quad 2(80 - S(T))
\end{aligned}
```

**Conclusion:** options can't go below £0 because you don't have to use them, but the forward has no max, so it can be negative. The payoffs are plotted in my spreadsheet below.

## Spreadsheet

- My spreadsheet allows the user to change the inputs: share price, strike price, call price, time to expiry (only positive values above 0 are valid for these 4 inputs) and interest rate (only values between 0% and 100% are valid).
- I then used the formulas in the summary to calculate the forward price and put-call parity price.
- I then checked if the put-call parity holds in rows 12 and 13. (calculating both sides separately). They were both equal, so it holds.
- I then made a table to show the different call and put payoffs at different share prices at expiry. I then showed the profits using the payoffs (profit = payoff - price paid). I also showed the forward payoff by subtracting the forward price from the share price at expiry.
- In my chart I showed the call, put and forward payoffs at different share prices at expiry. Only forward payoff goes into the negatives as it doesn't have a max. The call and put display hockey stick like shapes as they are bounded by 0 (i.e. they have a max).

[06-EquitiesDerivatives.xlsx](../spreadsheets/06-EquitiesDerivatives.xlsx)

![Week 6 spreadsheet](../images/06-EquitiesDerivatives.png)
