---
description: >-
  The main choices in designing a network coin tax: what it covers, how often it
  is collected and how much it charges.
---

# Designing a network coin tax

A network coin tax is the most promising way for a Web3 smart contract platform to raise treasury income over the long term. Three choices shape how it works: what it covers, how often it is collected and how much it charges. [Money](https://money.economy2.org) develops the full design, which it calls a holding charge or demurrage, in its [recommended implementation](https://app.gitbook.com/s/xwjyaRb9UzRquIkd6xoH/web3-network-coins/recommended-demurrage-implementation).



## What the tax covers

If people could avoid the tax by moving their coins to a particular kind of account or contract, many would do so, and a market would grow in tools to help them. The tax should therefore apply to every account and contract across the network, so that it cannot be avoided and everyone is treated equally. Anyone who holds the coin and uses the network needs to take it into account.

Money adds one refinement: reduced, but never zero, rates for coins that directly support the network, such as coins staked to secure it or provided as exchange liquidity. Any reduction should depend on the function the coins perform, not on who holds them.

Contracts can still guarantee that a set amount of coins will be available to someone on a future date. They simply need to hold enough extra coins to cover the tax that will be charged until then. Contracts can also let people top up their balance later, which may be needed if the tax rate changes after the contract is created.



## How often it is collected

How often the tax is collected affects how people behave. Compare collecting it once a year with collecting it once a day.

With a yearly tax, people can forget about it until the collection date approaches. As the date gets closer, they have a growing reason to spend their coins before the tax is taken, as long as the people they pay cannot quickly spend or invest the coins themselves. The larger and less frequent the charge, the bigger the spike in activity, as people try to offload as many coins as possible.

With a daily tax, each charge is so small that there is little reason to rush to spend before it is taken. Smaller, more frequent charges have a more gradual and consistent effect on behaviour, and avoid sudden spikes in transactions that could make the network less stable.

Small, frequent charges are therefore best. Possible intervals include every 1, 2, 4, 6, 8, 12 or 24 hours. Money suggests expressing the tax as an annual rate that builds up in small increments, settled either at regular intervals or whenever a balance is used, as long as both give the same predictable result.

The right interval also depends on how much it costs to collect the tax across the network. Collecting more often smooths behaviour but costs more to run, so the two need balancing. Experiments that measure the cost of collection and its effect on behaviour and transaction volumes would help find the best interval.



## How much it charges

The tax could be a fixed amount or a percentage of the coins held. A fixed amount would mean the wealthiest holders pay the smallest share of what they hold. A percentage treats everyone equally: the more someone holds, the more they pay, in proportion to their holdings.

A tax that is too small may not raise enough income to matter. One that is too high could drive people to other networks because of the ongoing cost.

The right level depends partly on how well the treasury can use the income. Any increase needs a funding process able to turn the extra money into a good return for the network. If a treasury allocates funds poorly, rival networks with more effective funding processes could overtake it. How well funding works will largely decide how fast a network improves.

Networks would benefit from starting with a small tax, and showing that their funding process works, before considering any increase.

If a treasury's funding process consistently creates a lot of impact, there could be a strong case for raising the tax. Holders could gain from the rise in the coin's value that the funded initiatives bring, and that gain could outweigh the cost of the tax. The tax should be especially effective at funding new features and uses. Even if the coin's value did not rise by more than the tax, more features and uses could be reason enough to raise it.
