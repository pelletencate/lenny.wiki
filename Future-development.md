# Strategy goals

These are the things Lenny should be able to do:

* Place loan orders on Poloniex
* Accumulate lending book historical data
  - It should store the rate every certain interval
  - It should store the density of the lending book (i.e. rates for various depths)
  - It should be able to say for a certain depth how common the current rate has been over the last 60 days.
* Accumulate order history
  - It should store how long it takes for an order to be fulfilled.
* Make strategic decisions
  - It should decide on the optimal rate
  - It should decide on the optimal depth to use in order to figure out the optimal rate
  - It should decide on the optimal length
* Be configurable
  - Configurable minimum order size
  - Configurable minimum rate
  - Configurable liquidation date (i.e. future date that )
* Be cool!
  - Make awesome calculations with cool graphics, estimated profit and more cool stuff like that.
  - Keep a multi-level log of actions and considerations

# Strategic considerations:

* The available rates in the lending book are very variable, so the challenge is to make the best possible use of high rates and spikes in the market, while keeping as much as possible money lent (preferably at the highest possible rate), even when the rates in the lending book are low.
* To do this, the bot needs to spread into multiple lending orders.
  - When you have a lot of orders, chances are higher that one of them will expire very soon, so when rates are high, so there will be more money available to invest at any given time, and since we can specify the duration, therefore we can benefit more from 
  - When the market goes up fast, you want to benifit from the upswing, and have orders with higher rates as well as lower rates in the book at the same time.
  - Q: How to decide the order size? Based upon 