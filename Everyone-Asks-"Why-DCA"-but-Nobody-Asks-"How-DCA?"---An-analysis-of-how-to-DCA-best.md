# Table of Contents
* What is DCA and why should I do it?
* My Hypothesis
* TLDR
* A Quick Summary of What I Did
* Case 1 (gains) - Shortest start-end timeline (All strategies)
* Case 2 (gains) - Longer start-end timeline
* Case 3 (losses)
* Case 4 - All price periods for DCA 1 day vs DCA 28 days
* Why the Number of Buys Matters
* Future ideas
---
## What is DCA and why should I do it?
Dollar-cost averaging (DCA) is an investing strategy that involves buying $X of shares/cryptocurrencies every day/week/month for a set amount of time. It also usually involves buying a percent (usually 30%-50%) of your total cash, right away.

For example, if you had $1,000 and you wanted to DCA into ETH, you could do the following. 
- Immediately buy $500 worth of ETH (50% of you starting amount)
- Setup reoccurring monthly buys of $100 worth of ETH for 5 months.

But why do this?
The answer is to reduce volatility. 

Imagine if right as you bought $1,000 worth of ETH, the price spiked hard, only to crash 10% 1 day later. You'd be starting your investing journey with negative returns already! Welcome to the Bear Market bucko! 
The above example isn't even that extreme. Cryptocurrencies will often experience periods +30% or -20% in a matter of hours. With this kind of volatility what hope do you have of getting a good entry price? 
This is why with DCA we separate our by orders into pieces. While one order may get unlucky, if you DCA over a long period of time, you will not have to worry about volatility giving you a bad price. 

---
## My Hypothesis
Cryptocurrencies are extremely volatile and DCA helps reduce exposure to volatility. My thought is that DCA buys that happen more often should lead to lower exposure to temporary pumps. These pumps could impact the price you buy at and give worse returns compared to if you bought earlier or for a lower amount in that pump.  
  
Surely buying every hour should lead to a vastly different result compared to buying once a month?  
Right?

---
## TLDR
My hypothesis was dead wrong. For most long term time periods, a few months at least, how often your Dollar-cost Average (DCA) buys go through **does not** significantly impact the returns you get. Feels a little weird, doesn't it?
  
Unlike in my simulations, in the real world final returns are highly dependent on the fees you need to pay when buying.
If you have to pay a flat fee, like gas, the less buys, the better your returns.  
If you pay a % fee, like on a CEX, there is no significant difference in returns if you buy more times.  

To see why this happens, and how small the difference is, keep reading!

---
## A Quick Summary of What I Did
* I first combined historical USD/ETH price data from a Kaggle dataset, CoinBase and Binance
* To get examples of real price movements I created snippets of this historical price data called "price_periods". These price_periods are meant to be snippets of high level market activity.
  * For example, the price_period "low to high to low" captures the price going from a low value to a high value and then back to a low value
  * While it is true that, "past performance does not predict future results", I am not looking to max out gains. 
    * Instead I am trying to see, "Did DCA per X amount of time make a difference?
* With price_periods in hand, I ran simulations of what DCA-ing for intervals of 1 hour, 1 day, 1 week and 1 month would look like in different price_periods 

---
## Case 1 (gains) - Shortest start-end timeline (All strategies)
more text

---
## Case 2 (gains) - Longer start-end timeline
more text

---
## Case 3 (losses)
more text

---
## Case 4 - All price periods for DCA 1 day vs DCA 28 days
more text
    * Compare number of buys
        * Show difference for 1 strategy then show DCA 1 vs DCA 28 for all
    * Calculate cost with flat and %

---
## Why the Number of Buys Matters
more text

---
## Future ideas
more, more text <br />
test link to an image:
![Alt text here](https://github.com/varriaza/Strategy-Performance/blob/main/results/graphs/Final%20Annual%20%25%20Return%20for%20Strategies%20for%202018-2021_price_data.png)



