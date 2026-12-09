# 1. Interest rates

[Back to contents](../README.md)

## Summary

### Why money changes value over time
Do you think £67 today will be worth the same as £67 in 21 years?
The answer is most likely no, because:

- Inflation may decrease your purchasing power, so your £67 won't be able to buy the same basket of makeup in 21 years.
- Investing may increase your money's value, because the interest you earn will be added on top of your £67.

Interest is the reason your £67 would increase in value and interest rates measure how much more.

### Compound interest
Suppose you put your £67 in a savings account which pays the Bank of England base rate. 
- Your £67 is called the principal $P$.
- The money you earn is called interest.
- The percentage that determines how much interest you earn is called interest rate $r$, it is a yearly rate.

Now you want to know how much interest you earn after 1 year.
- The interest you earned is $rP$. It is a percentage of your $P$.
- The total you'll have after 1 year is:

$$
P + rP = P(1+r)
$$

#### Interest on interest
- In year 2, the interest is paid on the new total $P(1+r)$, instead of your original £67 $P$.
- At the end of year 2, you'll have:

$$
P(1+r)(1+r) = P(1+r)^2
$$

- Compound interest means the interest you earn is added to your new total, so the next time interest is paid, you earn it on your new total as well.
- Suppose your bank pays you interest multiple times a year, how much will you earn?

#### Paying interest more often
You always assume that the bank pays interest once a year ($n=1$) unless told otherwise. If the bank pays interest $n$ times a year, then our formula becomes:

$$
P\left(1+\frac{r}{n}\right)^n
$$

- Your $r$ which is a yearly rate gets split up into $n$ equal payments, so each payment is $r/n$.
- The $\left(1+\frac{r}{n}\right)^n$ is our growth factor per year.
- Now, suppose you want to know how much you'll earn if your principal stays in this account for several years.

#### Growing over T years
- Each year, your money is multiplied by the growth factor, so over T years it's multiplied by it T times.
- After $T$ years your total amount becomes:

$$
P\left(1+\frac{r}{n}\right)^{nT}
$$

- You only have one principal, which gets compounded $n$ times per year, so $nT$ times in total.

#### Let's use real figures
- The Bank of England base rate is currently 4%. (raised to 4% on 5 November 2026, source: [Bank of England](https://www.bankofengland.co.uk/monetary-policy/the-interest-rate-bank-rate))
- How much money will you have if you're paid interest every month after 21 years if you start with £67 with a 4% interest rate?
- $P$ = £67, $r$ = 4%, $n$ = 12, $T$ = 21

$$
67\left(1+\frac{0.04}{12}\right)^{12 \times 21} = \text{£}154.98
$$

- Now what if you're paid interest only once a year?
- $P$ = £67, $r$ = 4%, $n$ = 1, $T$ = 21

$$
67\left(1+\frac{0.04}{1}\right)^{1 \times 21} = \text{£}152.68
$$

The difference is only £2.30 over 21 years, so getting paid interest monthly versus yearly does not add as much value as you would think.

### The effective rate
How can we compare different accounts fairly? We could have the same $r$ but different amounts of interest depending on $n$. So the quoted rate doesn't tell you how much you actually earn in a year.

The effective rate shows you the interest you earn in one year as a percentage of your principal. Here is the formula:

$$
r_{\text{eff}} = \frac{P\left(1+\frac{r}{n}\right)^n - P}{P}
$$

- We simplified by factoring out $P$ and cancelling it.

$$
r_{\text{eff}} = \left(1+\frac{r}{n}\right)^n - 1
$$

- We subtract 1 because the 1 in the growth factor represents your original money, so we are just left with the growth.

Let's use the effective rate to compare our 2 examples.

- The effective rate for 4% paid yearly.

```math
r_{\text{eff}} = \left(1+\frac{0.04}{1}\right)^{1} - 1 = 4\%
```

- The effective rate for 4% paid monthly.

```math
r_{\text{eff}} = \left(1+\frac{0.04}{12}\right)^{12} - 1 = 4.07\%
```

- The monthly account is slightly better by 0.07 percentage points.

UK savings accounts advertise an AER (Annual Equivalent Rate) for this exact reason. It shows what you would earn in interest over a full year, factoring in compound interest.

### Continuous compounding
Suppose we get paid interest every minute, second or nanosecond. 

Our $n$ will continue to grow and approaches infinity $\infty$. The growth factor approaches $e^r$:

$$
\lim_{n \to \infty} \left(1+\frac{r}{n}\right)^n = e^r
$$

- So after T years, our formula becomes:

$$
P e^{rT}
$$

The effective rate under continuous compounding is $e^r -1$.
- This is the highest it can ever go for a given $r$.
- As $n \to \infty$ the growth factor keeps increasing towards $e^r$ but it never passes it.
- So the effective rate can never be more than $e^r -1$, however often the bank pays.

Let's use our examples:

| Compounding | Effective rate | £67 after 21 years |
|---|---|---|
| Yearly | 4% | £152.68 |
| Monthly | 4.07% | £154.98 |
| Continuous | 4.08% | £155.20 |

- As you can see the difference between yearly and monthly is £2.30. The difference between monthly and continuous is £0.22.
- The gaps get smaller as we approach $e^r -1$.

### Variable interest rates and the yield curve
So far $r$ has been constant, but we know that in reality $r$ is constantly changing. 

- Let $r=r(t)$ be the rate at time $t$. This is called the instantaneous rate, as it is the $r$ at that exact time and not over a time period.
- With continuous compounding your balance at time $t$ uses the total of all rates added up so far, so the formula becomes:

$$
P \exp\left(\int_0^t r(s)\,ds\right)
$$

The yield curve $\bar{r}(t)$ is the average rate between now and time $t$:

$$
\bar{r}(t) = \frac{1}{t}\int_0^t r(s)\,ds
$$

- The yield curve tells you the single constant rate that would grow your money to the same amount by time $t$.

### Inflation and real interest rates
As we said previously, inflation can reduce our purchasing power. 
- If your money grows by $r$ but prices grow by $i$ (inflation) and $r<i$, then the value of your money decreases.
- Your basket of makeup costs $(1+ i)$ times more and your money is $(1+r)$ times bigger, so:

$$
1 + r_{\text{real}} = \frac{1+r}{1+i} \quad \Rightarrow \quad r_{\text{real}} =
\frac{r - i}{1+i} \approx r - i
$$

#### Example 
- Let's use real figures.
- 4% interest rate with 3.6% CPI inflation (October 2026, Source: [ONS](https://www.ons.gov.uk/economy/inflationandpriceindices)) gives a real rate of:

```math
r_{\text{real}} = \frac{0.04-0.036}{1.036} = 0.39\%
```

### Rates of return
The idea is to know if your investment was worth it by looking at the return/profit it generated.
- Rate of return: R = (what you got back - what you put in) / what you put in. Basically the percentage increase between what you put in and what you got back.
- IRR (internal rate of return): the interest rate that makes the investment break even. Basically what money you put in = what you received back measured in present value. 



## My example
Lana Del Rey's Stove tour is coming up in 2030. A ticket today in 2026 costs £121. You currently have £116 ($P$) saved and have the choice to put it into one of two accounts, A and B.

- Account A offers: $r$ = 4.7%, paid monthly ($n$ = 12)
- Account B offers: $r$ = 4.85%, paid yearly ($n$ = 1)

- The ticket prices rise with general CPI inflation, which is currently 3.6% (October 2026, Source: [ONS](https://www.ons.gov.uk/economy/inflationandpriceindices)).
- $T$ = 4.

Let's calculate the effective rates for each account.
- The effective rate formula:

$$
r_{\text{eff}} = \left(1+\frac{r}{n}\right)^n - 1
$$

- The effective rate for account A:

```math
r_{\text{eff}} = \left(1+\frac{0.047}{12}\right)^{12} - 1 = 4.80\%
```

- The effective rate for account B:

```math
r_{\text{eff}} = \left(1+\frac{0.0485}{1}\right)^{1} - 1 = 4.85\%
```

Account B has a better $r_{\text{eff}}$ by 0.05 percentage points.

Let's calculate the ticket cost in 4 years.

- The ticket price in 2030:

$$
121 \times 1.036^{4} = \text{£}139.39
$$

Let's calculate how much you have after 4 years.

- Savings after 4 years for account A:

$$
P\left(1+\frac{r}{n}\right)^{nT} = 116\left(1+\frac{0.047}{12}\right)^{12 \times 4} = \text{£}139.94
$$

- Savings after 4 years for account B:

$$
P\left(1+\frac{r}{n}\right)^{nT} = 116\left(1+\frac{0.0485}{1}\right)^{1 \times 4} = \text{£}140.19
$$

We can afford the ticket with both accounts. Account A by 55p and Account B by 80p. Account B is the winning account.

Let's calculate the real rate of the winning account B:

```math
r_{\text{real}} = \frac{r - i}{1+i} = \frac{0.0485 - 0.036}{1+0.036} = 1.21\%
```

- All this tells you is that your savings grew 1.21% a year faster than ticket inflation.
- Although we beat the ticket inflation, it was only by 80p.

## Solved exercises
### Exercise 1.1 (from Exercise Sheet 1)

**Question:** Suppose you put £700 in a bank account with nominal interest rate 3%.
(a) How much money will be in the account three years from now if interest is compounded (i) annually , (ii) monthly, (iii) semi-annually, (iv) continuously?

(b) Find the effective interest rate for each case.

(c) If inflation is 2%, find the inflation-adjusted interest rate for each case.

(d) If interest is compounded semi-annually, how long until the balance reaches £1,000?

**Solution:** $P = \text{£}700$, $r = 0.03$, $T = 3$.

**(a)** Using $P\left(1+\frac{r}{n}\right)^{nT}$ and $Pe^{rT}$ for continuous compounding:

```math
\begin{aligned}
\text{(i) } n=1: &\quad 700\left(1+\tfrac{0.03}{1}\right)^{1 \times 3} = \text{£}764.91 \\
\text{(ii) } n=12: &\quad 700\left(1+\tfrac{0.03}{12}\right)^{12 \times 3} = \text{£}765.84 \\
\text{(iii) } n=2: &\quad 700\left(1+\tfrac{0.03}{2}\right)^{2 \times 3} = \text{£}765.41 \\
\text{(iv) } n \to \infty: &\quad 700e^{0.03 \times 3} = \text{£}765.92 \\
\end{aligned}
```

**(b)** Using $r_{\text{eff}} = \left(1+\frac{r}{n}\right)^n - 1$ and $e^r - 1$ for continuous compounding:

```math
\begin{aligned}
\text{(i) } &\quad (1+0.03)^1 - 1 = 3.000\% \\
\text{(ii) } &\quad \left(1+\tfrac{0.03}{12}\right)^{12} - 1 = 3.042\% \\
\text{(iii) } &\quad \left(1+\tfrac{0.03}{2}\right)^{2} - 1 = 3.023\% \\
\text{(iv) } &\quad e^{0.03} - 1 = 3.045\%
\end{aligned}
```

**(c)** Using $r_{\text{real}} = \frac{r_{\text{eff}} - i}{1+ i}$ with $i = 0.02$ and the effective rates from (b):

```math
\begin{aligned}
\text{(i) } &\quad \frac{0.03 - 0.02}{1.02} = 0.980\% \\
\text{(ii) } &\quad \frac{0.030416 - 0.02}{1.02} = 1.021\% \\
\text{(iii) } &\quad \frac{0.030225 - 0.02}{1.02} = 1.002\% \\
\text{(iv) } &\quad \frac{0.030455 - 0.02}{1.02} = 1.025\%
\end{aligned}
```

**(d)** Solve for $T$:

```math
\begin{aligned}
700\left(1+\tfrac{0.03}{2}\right)^{2T} &= 1000 \\
2T \ln\left(1+\tfrac{0.03}{2}\right) &= \ln\left(\tfrac{1000}{700}\right) \\
T &= \frac{\ln\left(\frac{1000}{700}\right)}{2\ln\left(1+\frac{0.03}{2}\right)} = 11.978 \approx 12 \text{ years}
\end{aligned}
```

**Conclusion:** More frequent compounding marginally increases your money and inflation decreases the real rates.

### Exercise 1.6 (from Exercise Sheet 1)

**Question:** Credit card company A charges a 23.4% nominal rate compounded daily, B charges 23.5% compounded monthly and C charges 24.2% compounded annually. Which company offers the best deal?

**Solution:** Compare effective rates using $r_{\text{eff}} = \left(1+\frac{r}{n}\right)^n - 1$:

```math
\begin{aligned}
\text{A: } &\quad \left(1+\tfrac{0.234}{365}\right)^{365} - 1 = 26.35\% \\
\text{B: } &\quad \left(1+\tfrac{0.235}{12}\right)^{12} - 1 = 26.20\% \\
\text{C: } &\quad (1+0.242)^{1} - 1 = 24.20\%
\end{aligned}
```

**Conclusion:** Since you're borrowing, company C is the best as it has the lowest effective rate 24.20\% which means you pay the least interest. Although C has the highest quoted rate, it is the cheapest as it is only compounded once a year.

## Spreadsheet
- My spreadsheet lets the user input different variables like principal $P$, nominal rate $r$, years $T$ and inflation $i$ in the shaded cells.
- The table also compares the compounding frequencies, showing the effective rate, final amount and real rate for each.
- I have included a graph that shows the effective rate flattening as $n \to \infty$.
- I used formulas so that when the variables are changed the outputs are still correct, with sources noted for the inputs.
- I made sure that no negative $r$, $P$ and $T$ can be inputted.

[01-InterestRates.xlsx](../spreadsheets/01-InterestRates.xlsx)

![Week 1 spreadsheet](../images/01-InterestRates.png)
