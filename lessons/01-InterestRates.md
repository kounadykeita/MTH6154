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
- In year 2, the interest is paid on the new total P(1+r), instead of your original £67 $P$.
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

## My example

A situation you made up (your own numbers, not the ones in the lecture
notes), worked step by step.

## Solved exercises

## Spreadsheet

[01-InterestRates.xlsx](../spreadsheets/01-InterestRates.xlsx): what it
does, which cells to change and what to look at.
