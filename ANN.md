[ANN] Sugarchain [CPU] Launching 2019/08/23 15:00 UTC
=============================================================


Sugarchain
----------
one-CPU-one-vote, the world's fastest PoW blockchain


Specifications
--------------
 - Block time: `5 seconds`
 - Difficulty: SugarShield-N510 (based on Zcash's modification of Digishield)
 - Block reward: `42.94967296 SUGAR`
 - Halving interval: `12,500,000` Blocks (approx. 2 years)
 - Total supply: `1,073,741,824 SUGAR`
 - PoW algorithm: YespowerSugar (based on Yespower 1.0.1)
 - Port: 34230 (RPC 34229)
 - Premine: None (NO ICO, NO Presale)


The world's fastest PoW blockchain
----------------------------------
 - 5 seconds transaction speed
   - 120x faster than Bitcoin
   - 30x faster than Litecoin
   - 12x faster than Dogecoin
 - Stable transaction time: Even if the hash power suddenly increases, the block time keeps 5 seconds. It is against hash attacks.
 - Don't worry about orphan blocks: The average orphaned rate is under 3% and no problem occurs.


Perfect block reward halving
----------------------------
 - Halving is everything: Bitcoin is valuable because its total supply has been strictly limited, unlike traditional currencies. This total supply is controlled only by that halving. There is nothing else. We made this halving better.
 - Block reward: The block reward should be a power of two. So that it halves correctly. ie) `2^32/100000000 = 42.94967296 SUGAR`
 - Halving schedule: Interval `12500000 blocks (5^8*32)` is about 2 years (exactly 1.9818619989852864... years). The total number of halvings is `33 times`, and it is expected to take about `66 years`.
 - Total supply: `1073741824 SUGAR` in theory and `1073741823.875 SUGAR` in actual. The difference is `0.125 SUGAR`. One Satoshi (0.00000001) limitation makes this difference. In addition, this number is meaningful. `1 GB = 1073741824 Byte (2^30)`.
![halving chart](https://github.com/sugarchain-project/yumekawa-utils/blob/master/max_money/max_money.png)
![halving table](https://github.com/sugarchain-project/yumekawa-utils/blob/master/max_money/excel.png)


one-CPU-one-vote
----------------
"31/Oct/2008 Proof-of-work is essentially one-CPU-one-vote" Satoshi Nakamoto said about the importance of decentralized mining in his whitepaper. We want to create a blockchain that anyone can do mining easily without any entry barriers.
 - CPU mining only
   - YespowerSugar (based on Yespower 1.0.1) is only for Sugarchain, not compatible with other Yespower coins.
   - The minimum difficulty (powlimit) is set low enough for two reasons. The first is to handle fast block time. The second is to allow mining on slow CPUs.
 - Mining efficiency: 
   - According to the test results, the most efficient at 8 threads on a single CPU.
   - YespowerSugar is more suitable for older CPUs, because it is essentially a multi-threading resistor. Suitable for smartphones and raspberrypi.
 - NO GPU: GPU mining is not possible.
 - NO ASIC: ASIC mining is not possible.


Other advantages
----------------
 - Native segwit (Bech32) address as default: It starts with `sugar1q...`
 - Fast blockchain synchronization: Using sha256d in header indexing, the initial synchronization speed is as fast as Litecoin.


FAQ
---
 - Disk space requirements: Blockchain size growth is around `10 MB per 1 day` and 3.65 GB per 1 year.
 - Network rules: To prevent fraud and timestamp attacks, nodes should be within `70 seconds` of accurate internet time. Or it will be banned.
 - Selfish mining & time warp attack: Fraud techniques for manipulating timestamps are already known. We use a future time limit (FTL) to prevent this. Blocks that differ `60 seconds` or more from the current head will be banned. (credit: zawy12)


Appendix
--------
 - Block time vs difficulty at first launching on testnet 

   To keep the block time 5 seconds, SugarShield-N510 adjusts the difficulty level. Unlike the Zcash's modification version, we use a moving average of `510` blocks (about 42.5 minutes). It counts from block 1, an adjustment is made at block 511, and the actual control begins at block 512. [(log: time-diff)](https://github.com/cryptozeny/difficulty/blob/master/examples-ANN/main.Sugarchain(t5)-YP-DS(n510)-13536.log)

![blocktime vs difficulty](https://github.com/cryptozeny/difficulty/blob/master/examples/test.Sugarchain(t5)-YP-DS(n510).png)

 - Nonce distribution at first launching on testnet 

   The nonce is randomly well distributed. Difficulty changes but no bias. [(log: nonce-diff)](https://github.com/cryptozeny/difficulty/blob/master/examples-ANN/NONCE-main.Sugarchain(t5)-YP-DS(n510)-13548.log)

![nonce vs difficulty](https://github.com/cryptozeny/difficulty/blob/master/examples/NONCE-test.Sugarchain(t5)-YP-DS(n510).png?raw=true)


Wallet
------
Generate blocks in debug console (bech32 address recommended)
```
getnewaddress
> sugar1q...
generatetoaddress 1 sugar1q...
```
 - [SHA256SUMS](https://github.com/sugarchain-project/sugarchain/releases/download/release/SHA256SUMS.asc)
 - [Win64](https://github.com/sugarchain-project/sugarchain/releases/download/release/sugarchain-0.16.3.19rc1-win64-setup-unsigned.exe)
 - [Win32](https://github.com/sugarchain-project/sugarchain/releases/download/release/sugarchain-0.16.3.19rc1-win32-setup-unsigned.exe)
 - [Linux64](https://github.com/sugarchain-project/sugarchain/releases/download/release/sugarchain-0.16.3.19rc1-x86_64-linux-gnu.tar.gz)
 - [Linux32](https://github.com/sugarchain-project/sugarchain/releases/download/release/sugarchain-0.16.3.19rc1-i686-pc-linux-gnu.tar.gz)
 - [OSX](https://github.com/sugarchain-project/sugarchain/releases/download/release/sugarchain-0.16.3.19rc1-osx-unsigned.dmg)
 - ARM 32/64: comming soon
 - Source: The source code will be published three months after launch for some reasons. Thank you for your understanding.

CPU miner
---------
- cpuminer-opt-sugarchain:
comming soon

Pools
-----
 - 1pool:
comming soon
 - 2pool:
comming soon


Explorer
--------
 - 1explorer:
comming soon
 - 2explorer:
comming soon


If you are interested in the Sugarchain project, come to [Discord](https://discord.gg/rm7HHv6) and please follow us on [Twitter](https://twitter.com/sugarchain_dev).