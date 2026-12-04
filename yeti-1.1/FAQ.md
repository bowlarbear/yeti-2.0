# Yeti 1.1 FAQ

## Who is this for?

Yeti 1 is a cold storage solution for bitcoin. A Yeti 1 wallet previously required the [Yeti Cold](https://yeticold.com/) website along with associated [Python scripts](https://github.com/JWWeatherman/yeticold) to exist for the easiest user experience. This helper software will be deprecated. This guide explains to all users of a Yeti 1 wallet how to spend their funds moving forward.

## Does a user of a Yeti 1 wallet need to "upgrade" to a Yeti 2.0 wallet?

This guide was not created as a result of any dire security faults found within Yeti 1. This guide was not written as a result of emergency
or crisis. You are not required to upgrade. However, it is the opinion of the Maintainers that users of Yeti 1 **should** upgrade to a Yeti 2.0 wallet. These reasons are as follows:

1. The Yeti 1 software found at [yeticold](https://github.com/JWWeatherman/yeticold) will no longer be maintained. A smooth user experience cannot be guaranteed.

2. No serious bugs that could result in the loss of funds have ever been found in Yeti 1, however, we cannot claim this will continue in perpetuity. Since the Yeti 1 repo will no longer be maintained, the codebase will not be reviewed if such an exploit were to be discovered.

3. A Yeti 1 wallet requires the user to trust that JWWeatherman (the creator of Yeti 1.0 Levels 1-3), through either incompetence or malice, didn't write a bug into the software that could result in the loss of funds. Comparatively, Yeti 2.0 requires less trust. For example, Python scripts are not required for it to function properly.

4. Due to technical constraints at the time Yeti 1's software was written, change addresses were not written into the descriptor. For practical purposes this means that entire unspent transactions (UTXOs) have to be spent to move funds. For example, if you sent 1 BTC to a Yeti 1 wallet in one transaction, it would be impossible to spend 0.5 BTC. Nevertheless, there is a way for partial UTXOs to be spent, although it is outside the scope of this guide. Yeti 2.0 allows for partial UTXOs.

5. As you will soon discover, spending from a Yeti 1 wallet is tedious. [Yeti 2.0](https://github.com/bowlarbear/yeti-2.0) is significantly simpler.

[See this guide for spending from a legacy yeti wallet.](https://github.com/bowlarbear/yeti-2.0/blob/main/yeti-1.1/1.1-spending-guide.md)

## How does a Yeti 1 wallet work?

The Yeti 1 setup results in 7 distinct private keys. Each envelope holds one key, handwritten as a seed in the NATO phonetic alphabet, plus a CD containing the descriptor. For the best protection against loss of the wallet (loss due to thieves, natural disasters, etc), these 7 envelopes
should have been geographically distributed. This could mean that these envelopes are separated across town, state lines, or continents. These envelopes are usually marked with something like "Do not open. Last will and testament of [your_name]. Hand deliver this only to next of kin or executor." Usually envelopes are given to family, friends, lawyers, safe deposit boxes, etc for storage.

A "3-of-7 multisig" means any 3 keys can be used to spend from the wallet. Thus, up to 4 keys can be lost and the Yeti 1 wallet remains usable. Additionally, a thief would need to recover 3 keys to steal funds.

The descriptor on each CD is the map of the wallet. It lists all 7 public keys and the rule that any 3 of them can spend. The 3 seeds alone cannot rebuild the wallet, so at least one copy of the descriptor is needed along with them. For redundancy, the descriptor is on its own CD along with each seed CD. Any 3 envelopes contain everything needed to spend. Having the descriptor on its own CD also means that a private key never touches the online computer.

Spending uses two computers. The online computer runs a watch-only wallet built from the descriptor. It can see the balance and create unsigned transactions, but it holds no private keys and cannot spend. The offline computer holds the 3 keys and signs those transactions. It never connects to the internet. Transactions travel between the two computers on a USB stick.
