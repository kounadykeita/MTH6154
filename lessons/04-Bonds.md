# 4. Bonds
[Back to contents](../README.md)

## Summary

### What is a bond?

Governments and companies issue bonds to raise capital, i.e. to get money to invest (e.g. in new buildings, staff, research or government spending).

You pay the issue price to buy the bond. Some bonds offer regular payments along the way, called coupon payments, which are a percentage of the face value (the principal). When the bond reaches its expiry, you're paid the redemption value.

A zero-coupon bond is a bond with no coupon payments: you buy it at the issue price and get one final payment at expiry.

### The present value of a bond

The PV of a bond is the PV of its cash flows, like [Week 2](02-PresentValue.md):

$$
PV = \frac{C}{1+r} + \frac{C}{(1+r)^2} + \dots + \frac{C}{(1+r)^T} + \frac{RP}{(1+r)^T}
$$

For a zero-coupon bond with face value 1, this is just $\frac{1}{(1+r)^T}$.

### No-arbitrage and the fair price

Arbitrage means making a risk-free profit without putting in any of your own money.

If a bond's price were below its PV, you could borrow the money, buy the bond, and its payments would pay off your loan with some left over, so you'd pocket a risk-free profit. Everyone would do this, pushing the price up until it equals the PV. So the fair price of a bond is its PV.

### Bond yield

The bond yield is the IRR of the bond:

- The interest rate that would make the bond fairly priced, given its issue price.

$$
P_0  = \sum_{i=1}^{n} \frac{C_i}{(1+r)^{t_i}} + \frac{RP}{(1+r)^T}
$$

- If the yield is lower than the market interest rate, the bond is a bad investment, because you'd earn more by putting your money in the bank.

### Spot rates

Interest rates depend on the term: if a lot of people want to borrow for the same term, demand goes up, so the interest rate for that term rises.

The spot rate $s_T$ is the effective annual rate for term $T$, similar to the effective rate from [Week 1](01-InterestRates.md). It lets us fairly compare term-dependent rates.

$$
(1+s_T)^T = 1 + r_T T \qquad D(T) = (1+s_T)^{-T}
$$

### Forward rates

A forward rate is an interest rate agreed today for lending between two future dates. It's fixed by today's spot rates: investing for 2 years straight must give the same as investing for 1 year and then rolling over at the forward rate, otherwise there'd be risk-free arbitrage.

$$
(1+s_{t_2})^{t_2} = (1+s_{t_1})^{t_1} (1+f_{t_1,t_2})^{t_2-t_1}
$$

## My example

## Solved exercises

## Spreadsheet












