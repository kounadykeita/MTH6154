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

KMakeUp issues a 3-year bond to fund a new factory. Face value £1,000, redeemable at par, 5% annual coupons (£50 a year). The market rate is 4%, the Bank of England rate from [Week 1](01-InterestRates.md). What's the fair price?

| Year | 1 | 2 | 3 |
|---|---|---|---|
| Cash flow | £50 | £50 | £50 + £1,000 |

**Fair price at 4%:** by no-arbitrage, the fair price is the PV of the cash flows:

```math
PV_{4\%} = \frac{50}{1.04} + \frac{50}{1.04^2} + \frac{1050}{1.04^3} = \text{£}1{,}027.75
```

- It's priced above £1,000 because the coupon rate (5%) is higher than the market rate (4%), so it pays more than a bank would.
- But you pay a premium for it, so at the fair price you earn the same as the market rate.

**Check: bond vs bank over 3 years** (each coupon is put in the bank at 4% when it arrives):

```math
\begin{aligned}
\text{Bank: } &\quad 1027.75 \times 1.04^3 = \text{£}1{,}156.08 \\
\text{Bond: } &\quad 50 \times 1.04^2 + 50 \times 1.04 + 1050 = \text{£}1{,}156.08
\end{aligned}
```

- They're the same, as no-arbitrage says they should be.

**What if rates rise to 5%**

```math
PV_{5\%} = \frac{50}{1.05} + \frac{50}{1.05^2} + \frac{1050}{1.05^3} = \text{£}1{,}000.00
```

- When rates rose, the price fell (PVs fall when rates rise).
- It's now exactly £1,000 because the coupon rate equals the market rate.

**Conclusion**

| Coupon rate vs market rate | Bond price |
|---|---|
| Coupon > market | Above face value (premium) |
| Coupon = market | At face value (par) |
| Coupon < market | Below face value (discount) |

- So bond prices have an inverse relationship to the interest rates, which links to duration in [Week 3](03-Immunisation.md).

## Solved exercises

### Exercise 4.6 (from Exercise Sheet 4)

**Question:** The no-arbitrage price of 1,000 zero-coupon bonds with maturity 1 year is £931 and of 1,000 zero-coupon bonds with maturity 3 years is £785. Calculate:

(a) the spot rates $s_1$ and $s_3$.

(b) the 2-year forward rate $f_{1,3}$.

**Solution:** The price of one unit zero-coupon bond is its discount factor: $V_1 = 0.931$ and $V_3 = 0.785$

**(a)** Using $V_T = (1+s_T)^{-T}$:

```math
\begin{aligned}
V_1 = \frac{1}{1+s_1} &\quad\Rightarrow\quad s_1 = \frac{1}{V_1} - 1 = 7.41\% \\
V_3 = \frac{1}{(1+s_3)^3} &\quad\Rightarrow\quad s_3 = \sqrt[3]{\frac{1}{V_3}} - 1 = 8.40\%
\end{aligned}
```

**(b)** Using the spot-forward relationship:

```math
\begin{aligned}
(1+s_3)^3 &= (1+s_1)(1+f_{1,3})^2 \\
f_{1,3} &= \sqrt{\frac{(1+s_3)^3}{1+s_1}} - 1 = 8.90\%
\end{aligned}
```

**Conclusion:**

Zero-coupon bond price give us spot rates directly and the spot rates then fix the forward rate.

### Exercise 4.5 (from Exercise Sheet 4)

**Question:** The 1, 2 and 3-year LIBOR rates are 3.5%, 4% and 4.7%, and the forward rates are $f_{3,5} = 5\%$ and $f_{4,5} = 4.9\%$. Calculate:

(a) $s_1$, $s_2$, $s_3$ and $f_{3,4}$.

(b) $s_4$.

(c) the PV of two payments of £100 after 3 and 4 years.

**Solution:**

**(a)** Using $(1+s_T)^T = 1 + r_T T$

```math
\begin{aligned}
s_1 &= 3.5\% \\
(1+s_2)^2 = 1 + 0.04 \times 2 &\quad\Rightarrow\quad s_2 = 3.92\% \\
(1+s_3)^3 = 1 + 0.047 \times 3 &\quad\Rightarrow\quad s_3 = 4.49\%
\end{aligned}
```

Lending from year 3 to 5 must give the same as lending from 3 to 4, then 4 to 5:

```math
\begin{aligned}
(1+f_{3,5})^2 &= (1+f_{3,4})(1+f_{4,5}) \\
f_{3,4} &= \frac{(1.05)^2}{1.049} - 1  = 5.10\%
\end{aligned}
```

**(b)**

```math
\begin{aligned}
(1+s_4)^4 &= (1+s_3)^3(1+f_{3,4}) \\
s_4 &= \sqrt[4]{(1+s_3)^3(1+f_{3,4})} - 1 = 4.65\%
\end{aligned}
```

**(c)** Discount each payment with its own spot rate:

```math
PV = \frac{100}{(1+s_3)^3} + \frac{100}{(1+s_4)^4} = 87.64 + 83.39 = \text{£}171.03
```

**Conclusion:** 

Each payment is discounted with the spot rate for its own term, not one single interest rate.

## Spreadsheet

- The user can change the face value, coupon rate, market interest rate, years to expiry (1 to 10, as the table has 10 rows) and market price in the shaded cells. I used data validation so only sensible values can be entered (e.g. rates between 0% and 100%).
- I calculated the fair price myself by adding up the PVs in the cash-flow table, then checked it against Excel's PV function, and they show the same value.
- The sheet labels the bond as a premium, par or discount bond, depending on whether the fair price is above, equal to or below the face value.
- The yield (found with Excel's RATE function) is the interest rate that would make the bond fairly priced at the market price. If the yield is greater than or equal to the market rate, it's a good investment.
- The bond vs bank check shows the value after T years of putting the fair price in the bank, versus buying the bond and reinvesting the coupons. They're equal because at the fair price the yield equals the market rate.
- The chart shows how the bond price is affected by the market interest rate: they have an inverse relationship, so as rates go up the bond price goes down. The curve bends (it's convex): the price drops get smaller as rates rise. If you try Years = 10, the curve gets steeper (the price is more sensitive to rates, because of the longer duration) and bends more (more convex).

[04-Bonds.xlsx](../spreadsheets/04-Bonds.xlsx)

![Week 4 spreadsheet](../images/04-Bonds.png)











