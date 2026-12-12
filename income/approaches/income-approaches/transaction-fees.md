---
description: >-
  A share of the fees paid on transactions goes to the treasury. Score: 15 out
  of 25.
---

# Transaction fees

<div align="left"><figure><img src="../../.gitbook/assets/income-network-fees.png" alt="" width="225"><figcaption></figcaption></figure></div>

Fees are charged when transactions are submitted to a network. They usually pay node operators, but some or all of them could also go to the treasury as income. In principle this creates a circular economy in which use of the network pays for the work the treasury funds.

Transaction fees can fund the treasury in two ways:

* **An added charge.** An extra amount is added to every transaction and sent to the treasury, for example raising fees by 20%. This gives steadier income, but keeps fees higher than they need to be. That discourages use and invites a rival network to offer the same service more cheaply.
* **A surplus over node costs.** Fees are kept as low as possible, and anything collected beyond what node operators need is passed to the treasury. This causes few lost transactions, but the income is smaller and less predictable.

People tend to move to the cheapest network over time, so the scores below assume the second way. An added charge may make more sense while a network is growing, when raising treasury income matters more than keeping fees at a minimum. [Designing transaction fees](../transaction-fee-approaches.md) looks at how fees should be set when a network coin tax funds the treasury instead.

<br>

## Scores

| Factor                      | Score            | Why                                                     |
| --------------------------- | ---------------- | ------------------------------------------------------- |
| Short-term income potential | 2                | A new network has few transactions                      |
| Long-term income potential  | 3                | Some income once fees exceed node costs, but unreliable |
| Incentive complexity        | 2                | Holders who never transact pay nothing                  |
| Malicious actor risk        | 4                | Hard to game, as long as spam is made costly            |
| Transaction deadweight loss | 4                | Low while fees are kept to a minimum                    |
| **Total**                   | **15 out of 25** |                                                         |

<br>

## Short-term income potential: Low

A new network usually has few transactions, so fees raise little. Some income is possible, but a meaningful amount needs the network to grow and attract much more use.

<br>

## Long-term income potential: Moderate

The treasury can earn a moderate amount once fees exceed the cost of paying node operators. But the network will keep trying to make fees as low as possible, so there is no guarantee of much income. The number of transactions can also vary widely, which makes the income unreliable.

<br>

## Incentive complexity: High

Everyone who transacts pays fees that help fund the treasury. This is a simple way to raise income, but it is not fair: only people who transact pay for maintaining and improving the network. If the treasury's spending raises the coin's value, people who simply hold the coin benefit without contributing, a free-rider problem.

It also creates an incentive to invest in the network but transact somewhere cheaper, gaining from other people's contributions while avoiding the fees they pay. Holders who leave their coins idle make the economy more stagnant and contribute least, yet still benefit from everyone else. The approach rewards passive holders most and penalises the most active and important users: the people who actually use the network regularly.

<br>

## Malicious actor risk: Low

Everyone pays the same fees under the chosen fee model. A high enough minimum fee is needed to stop spam transactions that could overwhelm the network. Beyond that, users gain nothing by changing how many transactions they make or how much they send. The main way to game the approach is to hold the coin without transacting, so as to avoid fees, and to use cheaper networks wherever possible.

<br>

## Transaction deadweight loss: Low

If fees are as low as possible, and go to the treasury only after node operators are fairly paid, there is little risk of lost transactions. The difficulty is that fees set to match expected demand are always a prediction. If fewer transactions arrive than expected, node operators would be underpaid. A small buffer in the fee protects against this, but the extra charge causes some deadweight loss, and the more transaction numbers vary, the larger the buffer needs to be.
