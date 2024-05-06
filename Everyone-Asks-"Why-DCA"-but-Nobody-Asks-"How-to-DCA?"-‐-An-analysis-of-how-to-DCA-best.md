# Table of Contents
* What is DCA and why should I do it?
* My Hypothesis
* A Quick Summary of What I Did
* TLDR
  * Dive Into The Data
* Specific Examples
  * Case 1 (Gains)
  * Case 2 (Losses)
  * Case 3 (Everything) 
* Conclusion
---
# What is DCA and why should I do it?
Dollar-cost averaging (DCA) is an investing strategy that involves buying $X of shares/cryptocurrencies every day/week/month for a set amount of time. It also usually involves buying a percent (usually 20%-50%) of your total cash, right away.

For example, if you had $1,000 and you wanted to DCA into ETH, you could do the following. 
- Immediately buy $500 worth of ETH (50% of you starting amount)
- Setup reoccurring monthly buys of $100 worth of ETH for 5 months.

But why do this?
The answer is, to reduce volatility. 

Imagine if right as you bought $1,000 worth of ETH, the price spiked hard, only to crash 20% 1 day later. You'd be starting your investing journey with negative returns already! Welcome to the Bear Market! 
The above example isn't even that extreme. Cryptocurrencies will often experience periods +30% or -20% in a matter of hours. With this kind of volatility what hope do you have of getting a good entry price? 
This is why with DCA we separate the buy orders into pieces. While one order may get unlucky, if you DCA over a long period of time, you will not have to worry about volatility giving you a bad price. 

---
# My Hypothesis
Cryptocurrencies are extremely volatile and DCA helps reduce exposure to volatility. My thought is that DCA buys that happen more often should lead to lower exposure to temporary pumps. These pumps could impact the price you buy at and give worse returns compared to if you bought earlier or for a lower amount in that pump.  
  
_**Surely buying every hour should lead to a vastly different result compared to buying once a month?  **_
_**Right?**_

---
# A Quick Summary of What I Did
* I first combined historical USD/ETH price data from a Kaggle dataset, CoinBase and Binance
* To get examples of real price movements I created snippets of this historical price data called "price_periods". These price_periods are meant to be snippets of high level market activity.
  * For example, the price_period "low to high to low" captures the price going from a low value to a high value and then back to a low value
  * While it is true that, "past performance does not predict future results", I am not looking to max out gains. 
    * Instead I am trying to see, "Did DCA per X amount of time vs per Y amount of time result in a different amount of profit?"
* With price_periods in hand, I ran simulations of what DCA-ing for intervals of 1 hour, 1 day, 1 week, 2 weeks and 1 month would look like in different price_periods 

---
# TLDR
I was happily surprised to find that my hypothesis was dead wrong. For most long term time periods, a few months at least, how often your Dollar-cost Average (DCA) buys go through ***does not*** significantly impact the returns you get.  
  
Feels a little weird, doesn't it? Why should buying every hour be equal to buying once every 28 days?  
Especially when one is SO MUCH more work!  

## Dive Into The Data
This is the data I found. Everything may as well be exactly equal. This isn't a cherry picked graph either. There are 4 more nearly identical graphs from 4 different price_periods.
![2018-2021_all_dca_final_annual_returns](https://github.com/varriaza/Strategy-Performance/blob/main/results/graphs/Final%20Annual%20%25%20Return%20for%20Strategies%20for%202018-2021_price_data.png)
<br />  
<br />  

In fact, if we show the difference in total returns over time (1 hr buys - 28 day buys), we see that the change is minimal (graph below). For a total of $10,000 invested, at max we have around a $150 difference. This is from a massive price spike, which then evened out in a month. At worst, this is at 1.5% difference. The lazy buys were even the better performer! 
![Difference_in_DCA_returns_over_time](https://github.com/varriaza/Strategy-Performance/blob/main/results/graphs/Price%20and%20Difference%20in%20Total%20Value%20vs%20Time%20for%20DCA%20every%201.0%20hour%20minus%20DCA%20every%2028%20days%20using%202018-2021_price_data.png)
<br />  
<br />    

If we take a look at the total # of ETH bought, over time, the reason for the similarity in end results becomes clear. 
![sub_section_of_purchased_ETH_over_time](https://github.com/varriaza/Strategy-Performance/blob/main/results/graphs/Amount%20of%20ETH%20Purchased%20vs%20Time%20for%20DCA%20every%201.0%20hour%20and%20DCA%20every%2028%20days%20using%202018-2021_price_data%20(sub%20section).png)  
In the graph above, we are looking at a zoomed in portion to better illustrate the example. A full chart can be found [here](https://github.com/varriaza/Strategy-Performance/blob/main/results/graphs/Amount%20of%20ETH%20Purchased%20vs%20Time%20for%20DCA%20every%201.0%20hour%20and%20DCA%20every%2028%20days%20using%202018-2021_price_data.png). While your buy prices for the hourly DCA are more consistent, the ETH volatility is not large enough to make this impactful. Even though this is the time of the massive price spike seen in the graph above this one (see ~2021-06)! This price spike is hardly visible in the amount of ETH purchased. 
<br />  
<br />  

I also tracked how many buys were made over the whole time period. In this case it was as if you DCA-ed from 2018 until late 2021. 35,064 trades yielded the same returns as just 53 (remember the graphs above). Talk about wasted effort!
![2018-2021_all_dca_number_of_trades_made](https://github.com/varriaza/Strategy-Performance/blob/main/results/graphs/Trades%20Made%20for%20Strategies%20for%202018-2021_price_data.png)

Note:  
Unlike in my simulations (where only a uniswap fee was taken), in the real world final returns are highly dependent on the fees you pay when buying.  
If you have to pay a flat fee, like gas, the less buys, the better your returns. Why pay gas for 35,064 trades when 53 will perform the same?  
If you pay a % fee, like on a CEX, there is no significant difference in returns if you buy more times.  

---
# Specific Examples:
General cases are ok, but sometimes it helps to compare DCA strategies under different market conditions. 
I will specifically compare scenarios for:
- Price starting from a high point, going to a low point and then going higher than it first started
  - 05/2021 to 01/2022
- Prices starting from a low point going high and then going low again (?)
  -  TODO - Figure out which time period to use here
These time periods are meant to symbolize a general trend of how DCA is the market going up/down

## Case 1 (Gains)  
First, here is the graph of price over time with the difference in value between the two strategies. The more negative the red line is, the more you would have earned from DCAing once a month vs once an hour.
<img src="https://github.com/varriaza/Strategy-Performance/blob/2523479da1f3e1cbb8b2963a06094e2c11617e6e/results/graphs/Price%20and%20Difference%20in%20Total%20Value%20vs%20Time%20for%20DCA%20every%201.0%20hour%20minus%20DCA%20every%2028%20days%20using%20High-Low-High-2.png" width="1000" />  
<br />  
<br />  

As you can see, the data supports the conclusion that it is not better to DCA more often. You again, got more ETH by being lazy about your DCA buys.
However, there is some variance here.

If you DCAed every 2 weeks, in this time period, you would have hit some bad timing and made slightly less than most other strategies.


<img src="https://github.com/varriaza/Strategy-Performance/blob/main/results/graphs/Final%20Annual%20%25%20Return%20for%20Strategies%20for%20High-Low-High-2.png" width="1000" />  
<br />  
<br />  

This "bad timing buy" is the risk you take with less buys. Sometimes you will buy at higher prices than average. However, it can also work in the opposite way, where you buy in at slightly lower prices and end up with more ETH. How risky you want to be with this depends on how long your buying horizon is (days, months or years?). If you will be buying for years, buying once every 1-3 months is probably fine. If your horizon is 3 months, buying once a month is risky. 

In fact, we can model that risk by looking at the volatility of the different DCA strategies. Enter the Sharpe and Sortino ratios. Sharpe represents the volatility of the positive and negative returns while Sortino represents the volatility of only the negative returns. Investors generally like high positive volatility, as that means "number go up", so it can be useful to ignore it when looking at negatives for strategies. But I wanted to include both for science. 

Sharpe of Returns and Sortino of Returns as a way to measure how volatile the returns were.  
Note: These ratios can only be used to compare against strategies **within the same time period**. You cannot take the numbers from one graph and compare to another! 
Sharpe  
<img src="https://github.com/varriaza/Strategy-Performance/blob/main/results/graphs/Sharpe%20of%20Returns%20for%20Strategies%20for%20High-Low-High-2.png" width="1000" />  
<br />  
  
Sortino  
<img src="https://github.com/varriaza/Strategy-Performance/blob/main/results/graphs/Sortino%20of%20Returns%20for%20Strategies%20for%20High-Low-High-2.png" width="1000" />  
<br />  
  
Trades made  
<img src="https://github.com/varriaza/Strategy-Performance/blob/main/results/graphs/Trades%20Made%20for%20Strategies%20for%20High-Low-High-2.png" width="1000" />  
<br />  

## Case 2 (Losses)
I also analyzed the performance of DCA strategies during a market cycle that starts from a low point, rises to a high point, and then falls back to a low point. Similar to Case 1, the graphs below illustrate the price over time and the difference in value between the two strategies.

<br />  
<img src="https://github.com/varriaza/Strategy-Performance/blob/main/results/graphs/Price%20and%20Difference%20in%20Total%20Value%20vs%20Time%20for%20DCA%20every%201.0%20hour%20minus%20DCA%20every%2028%20days%20using%20Low-High-Low-1.png" width="1000" />  
<br />  

While there is some variation of returns, the frequency of DCA does not significantly impact the outcome. At some points you have more and at others you have less. This happens in a bull market or a bear market. What we then should ask "is how volatile are 1 hour buys compared to 28 day buys"? Remember, volatility is a way to measure risk, and less risk for equal returns is good!  

<br />  
<img src="https://github.com/varriaza/Strategy-Performance/blob/main/results/graphs/Sortino%20of%20Returns%20for%20Strategies%20for%20Low-High-Low-1.png" width="1000" />  
<br />  

As we can see, there are some minor differences in Sortino values, but ultimately, they are almost completely the same.  
What we can conclude from this, is that a shorter buy period does not give better, or even less volatile returns!


## Case 3 (Everything)
The time between DCAs not making an impact was a common result over every test I created. So I made the following table of everything put together. 
<br />  
<img src="https://github.com/varriaza/Strategy-Performance/blob/main/results/graphs/Final%20Annual%20%25%20Return%20for%20all%20DCA%20strategies%20and%20all%20price_periods.png" width="1000" />  
<br />  

As you can see, for the same price period, it was too close to call any DCA strategy significantly better/worse. 


# Conclusion
Our analysis of different Dollar Cost Averaging (DCA) strategies revealed that the frequency of buys does not significantly impact the overall returns.   
This held true across different market cycles, whether it was a bull market or a bear market.   

We also examined the volatility of returns using Sharpe and Sortino ratios. These measures of risk-adjusted returns showed minor differences across strategies, but none were significant enough to declare a clear winner.  

It's important to note that these findings are based on historical data and market conditions.  
On AVERAGE, no strategy is better but I am sure it is possible to find lucky (or unlucky) scenarios where you don't buy that often. 
If you want to minimize the impact of these events, buy more often.  

In essence, whether you choose to buy every hour or every 28 days, the outcome is likely to be similar. 
This suggests that investors can choose a DCA strategy based on their personal preferences **and ability to follow through with**.  

After all, buying once a month is far easier than once a day.  