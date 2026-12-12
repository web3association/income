---
description: >-
  How to set transaction fees when a network coin tax pays for running the
  network.
---

# Designing transaction fees

Every transaction submitted to a Web3 network uses resources to process, verify and store information. Transaction fees usually help pay the node operators who provide those resources. They also discourage transaction spam and help manage demand when capacity is limited. If a network funds its operations through a network coin tax, the purpose of transaction fees changes: rather than raising income, they should mainly protect the network while keeping productive use as affordable as possible.

<br>

## The four fee approaches

* **Fixed fee.** A set charge for a transaction, whatever the value of the assets being transferred.
* **Percentage fee.** A charge calculated as a percentage of the value being transferred.
* **Finality fee.** An optional extra charge to prioritise a transaction, which may reduce how long a user waits for confirmation. It does not necessarily change the network's underlying finality rules.
* **Demand fee.** A charge that rises as the network nears or exceeds its capacity, and falls when capacity is available.

These approaches can be combined. For example, a network could use a low fixed fee in normal conditions and adjust it temporarily during congestion.

<br>

## When a network coin tax funds the network

A network coin tax can pay node operators and fund the treasury independently of transaction fees. If that income covers the cost of running the network, transaction fees no longer need to raise revenue.

This separates two objectives: **funding the network** and **protecting its capacity**. The network coin tax deals with the first, and transaction fees can focus on the second.

The goal then becomes keeping fees as low as possible without making the network less reliable. More productive use should be welcomed, rather than treated as a chance to take more income from users.

<br>

## Preventing transaction spam

Funding operations through a network coin tax does not make unrestricted free transactions practical. Transactions still use limited processing, bandwidth and storage. Without a cost or another effective limit, attackers could flood the network with transactions and stop legitimate users from reaching it, a form of denial-of-service attack.

Transaction fees make this behaviour costly. They do not guarantee protection against every attack, but they provide an important economic deterrent alongside technical safeguards.

A future identity solution could offer another way. If the network could reliably tell unique users apart, and stop attackers from cheaply creating unlimited identities, it might enforce fair usage limits without charging for every transaction. Such a solution would also need to protect privacy and stay accessible, and identity alone would not prevent spam without effective usage limits.

Until a suitable alternative exists, a minimum transaction fee remains a practical safeguard.

<br>

## Why a fixed minimum fee is needed

A fixed minimum fee makes sure every transaction has a cost, including transactions that transfer little or no value. Without one, a percentage-only fee would let attackers submit large numbers of tiny transactions at almost no cost, even though those transactions still use network resources.

A fixed minimum is therefore essential to closing that loophole. Its level should reflect the network's capacity, its resource costs and its need to resist spam, rather than any target for fee revenue. The processing and storage cost of a typical transaction is a useful starting point, although cost alone does not decide the right level of deterrent.

Fixed fees still weigh more heavily on small transactions, which particularly affects poorer users. They should be reduced wherever it is safe to do so. Scalable infrastructure helps, by letting the network support more activity without making ordinary transactions expensive.

<br>

## Percentage fees

Percentage fees are fairer in one important way: everyone pays the same share of the value they transfer. Unlike a fixed fee, the charge does not become proportionally smaller as the value of a transaction grows.

However, the value of a transaction is not the same as a user's wealth, and percentage fees create an undesirable incentive. Users making larger transfers may avoid transacting or move to cheaper networks, which drives away liquidity and use the network would otherwise want to attract.

If a network coin tax already funds operations, there is little reason to add this charge. The aim should be to keep the cost of productive activity as low as possible, not to maximise revenue from it.

A low fixed fee based on cost is therefore the more practical starting point: enough cost to discourage spam, without a charge that grows with the value transferred. A suitable identity-based alternative could eventually help reduce or remove even that minimum fee.

<br>

## Finality fees

Finality fees let users pay for priority. This can help share out scarce capacity, but it creates a built-in fairness problem: wealthier users can more easily afford faster service, while poorer users may face longer and less predictable waits.

Paid priority can also encourage competition over the order of transactions, including chances for front-running, which makes the network harder to use safely.

Where sharding and horizontal scaling let capacity grow with demand, the better goal is timely processing for everyone. Sharding spreads work across different parts of the network, while horizontal scaling adds capacity through more participating infrastructure.

These techniques do not remove every bottleneck, but they weaken the case for making paid priority a permanent feature. Expanding capacity is generally better than making users bid against one another for access.

<br>

## Demand fees

Demand fees raise the cost of transacting when the network becomes congested. As a routine response to growing adoption, this is undesirable: successful use should lead to more capacity, not persistently higher prices. Sharded, horizontally scalable networks should aim to keep up with that growth.

However, capacity cannot always expand immediately. Even a scalable network may face a sudden spike in demand, or a spam attack, before more node operators come online.

A temporary, flat increase in the fee could help at these times. Applied equally to similar transactions, rather than calculated from their value, it would make sustained spam more expensive and encourage activity that is not urgent to wait. If the extra income pays for more capacity, it could also encourage operators to bring resources online sooner.

When the network is quiet, the fee could fall below its normal cost-based level, as long as the network coin tax covers the shortfall and spam protection remains adequate. Lower fees would encourage productive use of spare capacity.

The aim should be a level of use that lets the network run efficiently while leaving room for growth and unexpected activity, not running at full capacity all the time. Demand-based changes should protect that balance rather than become another way to maximise revenue. Because higher fees also affect legitimate users, increases should be limited and reversed as capacity becomes available.

<br>

## Summary

Where a network coin tax covers the cost of running the network, a low fixed fee is the most practical starting point. It makes spam costly without charging users according to the value they transfer.

The fee should be set as low as is safe, to encourage as much productive use as possible. Percentage fees and paid priority are less desirable when revenue is raised separately and infrastructure can grow with demand.

Demand-based changes can still help: lowering fees when there is spare capacity, and raising them temporarily when sudden congestion threatens reliable access. The guiding principle is to fund the network separately, expand capacity as use grows, and charge only what is needed to protect legitimate activity. [Money](https://money.economy2.org) reaches the same conclusion: fees set near the minimum needed to prevent spam, with the holding charge funding the network.
