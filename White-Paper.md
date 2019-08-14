**CPIT**

A stable coins with a central bank intelligence algorithm
Themis (themis@cpitoken.com)
Version 0.99.1 (June, 19, 2019)
For the most updated version, see:
www.cpitoken.io

**ABSTRACT**

In today's global integration, what kind of trading medium do people need to use to implement the trading
process? The answer is a common currency like the US dollar.However, the world is diversified. Because of
the protection of each economy, the US dollar cannot be freely circulated as people hope. Even in the field of
cross-border settlement, which is widely used today, the US dollar settlement is also derived from the strong
EU and rises China's competition! Especially the US dollar has long since deviated from the gold standard. The emergence of Bitcoin and Ethereum seems to give us hope, but until today, ten years later, Bitcoin can't
be used as a trading medium for ordinary people like the US dollar. Price fluctuations are hindering Bitcoin
Ethereum and other digital currencies One of the biggest obstacles to widespread use.At present, there is no
central bank behind the cryptocurrency to implement monetary policy, so it does not ensure the stability of
the purchasing power of the currency, which means that the change in demand will bring huge fluctuations
in prices.If users can't ensure the stable purchasing power of their digital assets, they will never replace the
original stable currency with the cryptocurrency as the trading medium. We need a stable cryptocurrency like Bitcoin and Ethereum but with low volatility,This is the original
intention of our design CPIT. We first pay tribute to the designers of Basis, Nader Al-Naji, Lawrence Diao and Josh Chen!
For fully decentralized and the central bank intelligent algorithm agreement based on The quantity theory
of money, they give the true direction and theoretical cornerstone.This is because we used to be one of
them. we decided not to disclose our identity and use the new name in the developer community,Due to the
suspension 


* [CPIT Principle of value stability](#CPIT-Principle-of-value-stability)
* [The quantity theory of money](#the-quantity-theory-of-money)
* CPIT Agreement
* Determination of the exchange rate of tokens
* Stable Pool
* Multiple reverse adjustment
* Rapid contraction at special moments through the "bond currency" system
* Supply contraction
* Repayment of CPITBonds
* Price response
* APPLICATION CASE OF STABLE COINS
* "THE POST-USD ERA"
* Linked CPI (consumer price index)
* Linked to CPI (consumer price index) or exchange rate measurement of a package of goods
* OTHER ATTEMPTS TO STABLE COINS
* CPIT ECOSYSTEM
* EARLY ECOLOGICAL CONSTRUCTION
* PARTIAL TECHNICAL DESCRIPTION
* Create CPIT Wallet on Side Chain
* New node initialization
* Settings for Nodes
* Merkel Patricia tree
* Sharing
* Create block rewards
* TWO IMPORTANT FUNCTIONS
* Stable pool for two-way exchange
* Automatic trading system
* NODE CONSTRUCTION AND REVENUE
* Full node
* Lihgt node
* Main lihgt node
* Producer node
* SPECIAL REWARD
* Air drop award for agreement expansion
* Ecological core reward
* Early entrant offer
* The margin of early participants will float
* Early builders reward and ecological core green channel32
* Contact Us
* ATT

We simply locate the CPIT,Before this white paper:
# CPIT is a stablecoins.
But unlike the current stablecoins. of the form of fiat currency mortgages (such as USDT), because they are
No decentration, the endorsement of bank deposits makes them more like the digital representation of the
dollar, and the dollar itself is centralized.
It is also different from a stablecoins (such as dai) in the form of a mortgage digital asset. Although it achieves
decentralization, the automatic liquidation procedure will damage the interests of the users of the stable
currency and is forced rather than by their will. CPIT is based on the quantity theory of money, using intelligent central bank algorithm to achieve stable
price, without manual intervention, but through the intelligent algorithm to achieve the balance between
supply and demand of CPIT. CPIT will calculate and adjust the credit supply of the CPIT according to the exchange rate change (such as
the change of CPIT/USD exchange rate) through the protocol algorithm.This monetary policy implementation
approach is similar to that used by global central banks today. The difference is that CPIT is decentration, strictly enforces protocol algorithms, and does not require human intervention.It is also because of this that
CPIT can be understood as an algorithmic protocol based on central bank policy. The stable price is composed of three mechanisms: speculator adaptive, storage of multi-asset stable pool, CPIT supply algorithm protocol.

# CPIT is the global currency - The post-dollar era.
CPIT will abandon the dollar in the future and switch to CPI(consumer consumer price index) or a basket of
goods.When food and oil use the price of CPIT, CPIT will be widely used as a trading medium, and even really
start to replace the dollar in trading volume. CPIT will show the world its technology and opportunities: to develop an independent, transparent and
monetary policy that is more stable than any central bank's monetary policy.What does this mean for the
future?
CPIT requires three phases to become a universal currency:
The CPIT is released based on the sidechain technology. Anchoring the US dollar as a guide, opening the API to the exchange to enter the stable price stage. Determine the exchange rate through the Schelling point mechanism to anchor CPI or a package of goods, and
detach from anchoring the fiat money . There are three basic functions in any currency: means of exchange, unit of account and store of value.We
believe that price stability is a stepping stone to the widespread use of money.In this white paper, we will
introduce CPIT, the first robust, decentration, cryptocurrency that is secured by agreements to ensure price
stability.Specifically we will discuss the following points: 
• Application case for stablecoins: A valuable application case that proves that “price-stable
cryptocurrency will be your best choice”. 
• CPIT pricing principle: Based on the quantity theory of money, the CPIT protocol uses an intelligent
central bank algorithm to achieve a stable price. 
• “The post-dollar era”: What the world economy will look like with CPIT. 
• Other attempts to stablecoins: Why are other attempts to stablecoins not "stable"?

# CPIT Principle of value stability
The price stability mechanism used by CPIT is connected to the economic principles on which any central
bank depends.The most important principle is called the “The quantity theory of money
1”.
In this section, we will explain the following: • The quantity theory of money combines long-term price levels with the supply and demand of money. • How the CPIT protocol monitors changes in demand based on changes in exchange rates with linked
assets. • How CPIT achieves price stability: a detailed description of decentration token stabilization
agreement and how to “stable”. • How does the CPIT protocol determine the expansion and contraction of token supply based on
exchange rates. • How these actions enforced by the agreement motivate speculators to use CPIT as a trading medium, even in the short term 
## The quantity theory of money
History shows that with market ups and downs, people are more likely to make crazy and panic decisions in a
fragile economy.During the economic boom period, people have sufficient economic conditions and high
purchasing power, which has led to an increase in the price level, which also fuels the demand for wage
increases, which means that people will have more money.It is such an "inflation spiral" that took place in
Germany in the 1920s, Brazil in the 1980s and Argentina in the 1990s.
In the same way, during the economic recession, people are afraid of buying things, causing prices to fall, and
then people further postpone purchases, causing prices to continue to fall.This is the so-called "deflation
spiral" - this happened almost in the economic crisis of 2008.In both cases, any responsible central bank can
intervene to cut off these highly disruptive feedback loops.But how did the central banks intervene?
Imagine having a certain price level in an economy—for example, a predefined “package of goods” is worth
$100.Then the quantity theory of money believes that if you multiply each person's bank deposit by 2, then
the same "package of goods" will be worth $200 in the long run.Why? Although the nominal currency of
each person has doubled, the actual value of the goods remains the same.This means that people should be
willing to buy goods of the same value in twice the previous currency. 
This principle is vice versa: if we put half of people's savings, then in the long run, the same "package of
goods" should be worth only 50 dollars. Extending this concept, we considered a situation in which “the central bank tried to calm inflation”.High
price levels and continued growth mean that people are “too willing” to spend money.In order to restore the
price, we can limit this so that they have less money (as for how to do this, we will not talk about it for the
time being).The same applies to deflation - people are not willing to spend money, we give them more
money.This simple and important idea is that the central bank is stabilizing the price.Made by the
grid.Although the central bank's tools for implementing monetary policy may be esoteric and difficult to
understand, such as open market operations and un-invested capital2
, the high-ranking central bank can
accurately accomplish the following two things: • Expanding the money supply: If the central bank finds that the price level continues to fall, they pull
the price level up by increasing the money supply. • Shrinking money supply: If the central bank finds that price levels continue to rise, then they put the
price water by reducing the money supply go down flat. The expansion and contraction of the money supply can work because, as stated in the quantity theory of
money, the long-term price level of an economy is directly proportional to the total supply of the currency in
circulation.The following is one of the examples of this theory to maintain a stable coin price like CPIT: • Suppose you want to implement a fiat money hook like CPIT for $1 = 1 token.Then, according to the
exchange rate with the linked currency, the supply of tokens can be increased or tightened
proportionally. • First, let's talk about the total demand.Conceptually, total demand describes the total number of
people's demand for tokens:
Total demand = token price * total number of tokens in circulation
This is also known as the capitalization of the token, because the capitalization also describes the
total value of the token. • If x is used to indicate the amount of tokens in circulation, that is, the amount of tokens
supplied.Assuming the demand growth over the past few months has made the token current price at
$1.10, then:
Demand = $ 1.10 * x • To make the token recovery pegged to $1, assuming the demand is constant and let y be the expected
circulation quantity, then:
Previous demand = $ 1.10 * x After demand = $1.00 * y Previous demand = After demand
• The y that is solved is the token supply of $1.10 for the token to be restored to $1.00:
Y = X＊1.10
As roughly estimated above, the quantity theory of money found that if the transaction price of CPIT is
temporarily set to p, too high or too low, then the agreement can multiply the long-term price to $1.00 by
multiplying the existing supply by p. There are also some technical details that we will cover in subsequent chapters, including how fast theprotocol needs to respond, etc. but the core idea is to maintain long-term hooks just measure the CPIT price and adjust the token supply accordingly Just fine.
## CPIT Agreement
We find that, based on the quantity theory of money and the design use of CPIT, the number of CPIT
requirements is linearly expanded over time, and the agreement achieves a long-term balance by increasing
the number of CPIT rewards for each newly created block.At the same time, in a fixed period of time, as long
as the token supply can be adjusted in time according to the market price of the token, the CPIT can be
maintained for a long time to be linked to $1 or CPI. So how does the CPIT protocol measure the price of the
token? How is the expansion or contraction of the token supply adjusted? Here, we will answer these
questions by fully describing the CPIT protocol.At a higher price level, the agreement can be understood as
having the following characteristics: while having the "full technical performance of traditional
cryptocurrencies" (like Bitcoin):
• Linked assets are set by agreement.First, the agreement defines a linked asset.Can be USD, any Other fiat
currency , indices (such as consumer price index) or any "package of goods" .Then the agreement defines a
target price for the CPIT in its linked assets - for example, 1CPIT = $1.
•Monitor the exchange rate and determine the price by the Block chains will obtain CPIT/USD exchange rates
through Oracle System .This can also be achieved by decentration, which will be explained later.
• Blockchain will increase or decrease the amount of CPIT tokens based on exchange
rate deviations.
◇If the transaction price of CPIT fluctuates within a small range, the agreement will automatically open
the one-way exchange channel of the stable pool.
◇When the transaction price fluctuates downward, increase the number of Producer and lock more CPIT
to reduce the circulation.
◇When the trading price fluctuates upwards, the CPIT airdrop to the node, allowing more CPIT to enter
circulation.
It seems easier to understand the CPIT protocol compared to the Fed.Like the Fed, the CPIT blockchain
monitors price levels and adjusts the supply of tokens through open market operations—this includes adding
Producer to our system and rewarding CPIT to the Producer.Like the Fed, such operations are based on the
quantitative theory of money, predicting the underlying assets and generating long-term price indicators.The
following is the details of the CPIT protocol.
## Determination of the exchange rate of tokens
First, explain how blockchain gets the CPIT/USD exchange rate.Since this type of information is not related
to the blockchain technology itself, CPIT can only be implemented through the Oracle System, a system that
uploads external messages to the blockchain, in several ways:
• Trusted sources of information: The easiest way to do this is to upload an existing exchange to a blockchain
from a single source (such as Coinbase, Real-time currency exchange rates for Kraken or other large
5
exchanges.This is obviously a big point of centralization, but it is a value.I have to mention it.A trusted
source of information is an easy way to launch this protocol safely, even if part of the decentralization is
sacrificed Advantage.In any case, this is an effective way to provide CPIT/USD real-time exchange rates for
the CPIT blockchain project.
Although we also hope to be able to integrate into the exchange as soon as possible - because we are in
the CPIT project with several outstanding tokens in the world Fred Ehrsam, co-founder of Coinbase and
one of the Kraken board members of the French exchange, has been intimate Contact, but we have
noticed that if the CPIT agreement wants to obtain a strong exchange rate, it cannot rely on the exchange,
especially In the initial release phase, in order to ensure that the CPIT price is within the control of the
agreement.
• In addition, the CPIT/USD exchange rate does not take the liquid currency market between CPIT and
USD.In fact, the exchange rate can pass Calculated by any currency that is measured by CPIT.For example, if
CPIT is listed on the token-fiat currency exchange In case of trouble, the CPIT/USD data source can obtain
the CPIT/Bitcoin exchange rate in the currency exchange in advance.This is achieved by separately
including the Bitcoin/USD exchange rate.
• We can even create a CPIT-priced market more creatively, observing the CPIT prices of commodities with
known dollar prices.The price changes and uses this to estimate the exchange rate of CPIT/USD.
## Stable Pool
Quickly restore price anchors by storing a stable pool of multiple assets.
A stable price pool is set in the agreement, and various digital assets such as CPIT and ETH are stored in the
stable price account corresponding to the stable price pool (hereinafter ETH is used as an example). When
the CPIT price fluctuates, the agreement will automatically open the exchange channel:
• If the CPIT trading price fluctuates by 0.1% and the CPIT reaches $1.001, the CPIT one-way exchange
channel in the stable pool is opened. Anyone can exchange the $1.00 ETH to 1CPITt, which is equivalent to
automatically adding more CPIT to leave The stable pool will enter circulation, and the CPIT will soon
return to $1.00.
• If the CPIT trading price fluctuates by 0.1%, and the CPIT reaches $0.999, the ETH one-way exchange
channel in the stable pool is opened,anyone can exchange 1CPIT for ETH worth $1.00, and more CPIT
enters the stable pool. This is equivalent to automatically reducing the CPIT in circulation, and the CPIT will
soon return to $1.00.
If the value of the asset of the cryptocurrency in the stable price pool accounts for the ratio of the
circulation capitalization of the CPIT, which is greater than or equal to the price fluctuation ratio of the CPIT,
the stable pool can fully achieve the goal of stabilizing the CPIT price:
Stable price pool asset value / CPIT market value ≥ trading price volatility.
## Multiple reverse adjustment
From the analysis of the results of the stable pool, the number of digital assets in the stable pool account will
change every time the exchange channel is opened, especially when the price of the CPIT transaction
fluctuates greatly.That is, when the CPIT trading price fluctuates upward, the CPIT in the stable pool
decreases. When the CPIT trading price fluctuates downward, the ETH in the stable price pool decreases. To
maintain the stable number of CPIT and ETH in the stable pool, multiple reverses are designed in the
agreement Adjustment Program:
• When the CPIT trading price fluctuates by 1%, the agreement will air drop the CPIT of n to the node:
n=(current transaction price-1)* current liquidity
After n CPIT is air to the node, the actual liquidity will be greater than the actual demand, and the CPIT
transaction price will be downward.As a result, the CPIT flowing out of the stable pool will return to the
stable pool.
• When the CPIT trading price fluctuates by 1%, the agreement automatically increases the number of m
Producer:
m=(1 - current transaction price) * current liquidity / 10000CPIT
When the user becomes the producer, the ETH flowing out of the stable pool will be replenished, and the
in flowing CPIT will become The deposit of the producer will not participate in circulation.(The follow-up
ecological part explains the source of the stable pool)
We know that the amount of CPIT assets in the stable pool account will be supplemented during the block
creation process.The amount of ETH assets will determine the stability of the CPIT trading price when it
fluctuates downwards. Therefore, we must first analyze the source of ETH in the stable pool:
•In the initial release phase, when a user applies for Producer or a light node, the ETH get in the stable pool .
• When the CPIT trading price fluctuates from 0.1% to 1%, the stable pool is opened for one-way exchange,
and the exchange rate is $1.00 for ETH=1CPIT, which is lower than the exchange rate to attract more users
to transfer ETH to the stable pool.
• When the CPIT trading price fluctuates downward, the agreement automatically increases the number of
Producer, user transfers the ETH to the stable pool ,The Producer is obtained, and the number of
ETH in the stable pool account increases.
Thus, the CPIT agreement can fully realize the rapid response and price stability when the CPIT price
fluctuates upward.However, when the CPIT price fluctuates downward, we must also consider the
instability of the ETH quantity and ETH value stored in the stable pool account, and even the special
moments such as the black swan event, the CPIT transaction price is crazy (a very The imaginary
hypothetical scenario) fluctuates downwards, which depends on the “bond currency”system.
## Rapid contraction at special moments through the "bond currency" system
To shrink the supply of CPIT, the CPIT agreement defines two tokens.We give a clearer definition:
• CPIT:Temporary known as tokens, it is the core token of the system.They are linked to the dollar and
attempt to be the price benchmark for the exchange.The price expansion is designed to maintain a peg to
the dollar.
• CPITBonds: Temporarily referred to as bond currency, such tokens will be issued and auctioned by the
blockchain when the CPIT transaction price fluctuates by 20%.The bond currency itself is not linked to any
currency, and each bond currency can be used as 1CPIT in some future cases.Since the newly issued bond
coins are sold at less than 1CPIT at the open auction, you can expect the subscribed bond coins to bring a
very competitive premium and “interest”.Then the conditions for redeeming the bond currency are:
◇The blockchain is creating and allocating a new CPIT, which means that it has been determined that
the supply of CPIT needs to be expanded;
◇The bond currency has not expired, which means that the time after the bond issuance is less than 5
years;
◇All CPITbonds issued before this bond currency have been redeemed or expired;
## Supply contraction
The supply contraction is carried out in such a way that in order to destroy the CPIT in circulation, we must
appropriately encourage the token holders to “lock” their CPIT for future returns.This can be achieved by
issuing and selling bond coins through the blockchain. CPITBonds are sold in public auctions and often cost
less than 1CPIT. In return, in the case of a system expansion and all old bond currencies have been redeemed,
we have a promise that the bond currency can be "future can pay 1cpit" as long as the bond has not been
redeemed and is still in 5 years Validity period.
First, let's explain this public auction system.In order to sell the CPITBonds, a continuous auction mechanism
runs in the blockchain – the bidder can develop the bid price and the number of bids for the new bond
currency.In other words, auction participants can figure out how many CPIT they want to pay for each bond
and how many bond coins they want to bid at this price.For example, someone wants to buy 100 bond coins
at a price of 0.9CPIT.When the blockchain decides to shrink the token supply, it chooses the highest bid order
and converts the holder's token to the bond currency until enough CPIT is destroyed, as follows:
• Suppose the system needs to destroy 100CPIT;
• Suppose there are two orders in the order list: 1. Acquire 100 CPITBonds at a price of 0.8CPIT; 2. Purchase
100 CPITBonds at 0.4CPIT;
• The system will complete the order 1 and give the order 1 user 100 worth of 100*0.8 = 80CPIT.Then
complete part of the order 2, giving the user 50 coins worth 50*4 = 20CPIT.A total of 100CPIT were
destroyed.
The agreement sets an artificial bottom line for the price of the bond currency to ensure that it will not be
able to withstand future transactions due to excessive borrowing.We currently set this bottom line to
0.1CPIT.As far as the price fluctuations of the bond currency we have simulated, the exchange rate is fully
able to meet the broad needs of the CPIT demand model.A detailed description of the special content will be
published later.
## Repayment of CPITBonds
When the supply needs to expand, first, the blockchain counts all outstanding bond coins in order according
to the issue time.We refer to this ordered series of bond coins as the Bond Queue.Create a new CPIT token in
the expansion blockchain and assign it as follows:
• CPITBonds holders pay first, following the principle of first-in, first-out (fifo) order: if there are outstanding
CPITBonds, the block The chain converts 1:1 into CPIT in the order of the CPITBonds sequence.For example,
we need to create 100CPIT, then the longest batch of outstanding CPITBonds will be converted into
100CPIT.In other words, this kind of first The first-in, first-out sequence encourages people – the sooner
they participate in the reward, the earlier the CPITBonds will be in the next bond Redeem the currency
before it is issued.
• If the CPITBonds has been fully cleared, the system will allocate the remaining CPIT proportionally to the
Producer.for example, We need to create 100,000CPIT, there are 100 Producer in the system, and the
remaining unredeemed CPITBonds are 0,In the case, then each Producer will receive 1000 CPIT.
In order to prevent the rear speculators from paying too much attention to the new CPITBonds due to the
long queue of CPITBonds sequences, we have added a valid date to the CPITBonds.The longer the CPITBonds
sequence grows, the longer the CPITBonds that is placed behind the sequence is waiting to be paid.And this
will cause the price of new CPITBonds to fall – because speculators will start to demand higher returns
because of the extra time and risk.But if the price of the new CPITBonds drops to zero, then the system can
no longer continue to tighten the supply - a price of 0 means that no one will be willing to use CPIT to
exchange CPITBonds.In order to prevent this from happening, even if it has not been redeemed, we will
forcibly give all the CPITBonds in the sequence a five-year "validity period".The definition of the validity
period has been strictly simulated to ensure that even in the case of price fluctuations, the five-year period is
enough to form a robust system, and the price of the CPITBonds will be high enough.We reserve details for
this to be discussed later.
Conceptually, the CPITBonds sequence is similar to US Treasury bonds.Just as the US government will issue
Treasury bills and include them in national debt until the payment is made, the CPIT system issues CPITBonds,
joins the CPITBonds sequence, and then waits for payment.When there is too much treasury bonds, the
decline in confidence in treasury bills will lead to an increase in future borrowing costs, which will ultimately
be reflected in future inflation, higher future taxes or future defaults.By limiting the length of the CPITBonds
sequence and automatically clearing the old CPITBonds, the CPIT does not allow its future stability to be so
"heavy".On the contrary, the quantitatively issued CPITBonds with a valid period is transparent enough to
pay a tax for its future stability.In other words, this hits the current higher borrowing costs (expressed as the
unit price is too high when the CPITBonds sequence is short) and the lower borrowing costs when we really
need it (expressed as the CPITBonds price is too low – otherwise the CPITBonds sequence will be too
long) to achieve a balance.
In general, the expansion mechanism can also be understood through the following examples:
• Suppose there are 500CPITBonds in the bond currency sequence, 200 of which were issued five years
ago.At the same time, there are 20 Producers in the system.
• Suppose the system needs to create 1,000CPIT.
• The system automatically invalidates the 200 old CPITBonds, leaving the remaining 300 CPITBonds in the
sequence.If the system requires less than 300 CPIT, redemption of these old CPITBonds is
sufficient.However, the system needs to create 1,000 CPIT, so the 300 old CPITBonds will be redeemed
first.
• The system also needs to create 700 CPIT.So the system evenly distributes the 700 CPIT to the 20
Producers.So each Producer will receive 700/20 = 35 CPIT for use immediately.
## Price response
The quantity theory of money is long-term.When the blockchain takes action to expand or contract the
supply of tokens, is the exchange rate responsive enough?
Some people may worry about whether the CPIT agreement can respond to price changes instantly.In
particular, the protocol quantifies the processing of the response to the time period, which means that once
the system is impacted, the price becomes abnormally low or abnormally high before the protocol
responds.In addition, even if the agreement responds immediately,
The quantity theory of money of this monetary policy is only for long-term prices.So how can we ensure that
the exchange rate quickly returns to the peg level?
The agreement has designed a stable pool program. When the CPIT trading price has just fluctuated, the
stable pool will open the corresponding one-way exchange channel to ensure that the CPIT trading price
fluctuations are the fastest constraint.
The key point is that when the speculator finds that the price is below the peg and he believes the
agreement will respond quickly and the price will eventually be corrected, then he will be motivated to buy
the CPIT – because he expects the current Falling prices can make the agreement "capitalized" in
response.
But the actual result is that the price will rise back to the previous hook even before the agreement makes
any response.Similarly, when speculators raise the price of CPIT too high (higher than the hook), then he may
short, but doing so puts pressure on the price and recovery hook.
Speculators taking long and short strategies can also be understood as providing liquidity for CPIT peak
demand.The buffer is applicable until the agreement responds and after the agreement has been responded
to (before the long-term price predicted by the number of currencies is effective).Therefore, as long as there
are sufficient liquid assets and the providers of these liquid assets believe that the CPIT agreement can
restore the CPIT supply to the peg level before the liquidity is exhausted, then we should expect no matter
what the token price and what kind of asset or index Hooks, the deviations that occur will be minimal.