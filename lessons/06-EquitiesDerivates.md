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

## Solved exercises

## Spreadsheet
