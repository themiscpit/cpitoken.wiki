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
