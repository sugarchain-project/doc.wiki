[ANN] Sugarchain [CPU] Launching 2019/08/xx 00:00 UTC
=====================================================


Specifications
--------------
 - Block Time: `5 Seconds`
 - Difficulty: DigiShieldSugar (based on Zcash modification)
 - Block Reward: `42.94967296 SUGAR`
 - Halving Interval: `12,500,000` Blocks (approx. 2 years)
 - Total Supply: `1,073,741,824 SUGAR`
 - PoW Algorithm: YespowerSugar (based on Yespower 1.0.1)
 - Port: 34230 (RPC 34229)
 - Premine: None (NO ICO, NO Presale, NO Premine)


The world's fastest PoW blockchain
----------------------------------
 - 5 seconds transaction speed
 - Stable difficulty adjustment: even if the hash power increases suddenly, the difficulty is controlled to maintain a stable 5 seconds block time. DigiShieldSugar does it.
 - Don't worry about orphan blocks: the average orphaned rate is under 3% and no problem occurs.
 - Fast sync: using sha256d in header indexing, the the initial synchronization speed is as fast as Litecoin.
 - The blockchain size is around 10 MB per 1 day and 3.65 GB per 1 year.


Perfect block reward halving
----------------------------
![halving chart](https://github.com/sugarchain-project/yumekawa-utils/blob/master/max_money/max_money.png)
![halving table](https://github.com/sugarchain-project/yumekawa-utils/blob/master/max_money/excel.png)

 - Halving is everything: bitcoin is valuable because its total supply has been strictly limited, unlike traditional currencies. This total supply is controlled only by that halving. There is nothing else. We made this halving more perfect.
 - Block reward and halving schedule: the block reward should be a power of two. So that it halves correctly. ie) `2^32/100000000 = 42.94967296 SUGAR`
 - Total supply: `1073741824 SUGAR` in theory and `1073741823.875 SUGAR` in actual. The difference is `0.125 SUGAR`. one satoshi (0.00000001) limitation makes this difference. In addition, this number is meaningful. `1 GB = 1073741824 Byte (2^30)`.


one-CPU-one-vote
----------------
 - CPU only & NO GPU: YespowerSugar developed based on Yespower 1.0.1 for CPU only mining. It is for Sugarchain only, not compatible with other Yespower coins. Because the block time is very fast, the minimum difficulty is set so low, which is important. In addition, GPU mining is not possible.
 - ASIC Resistant: As everyone knows, ASIC resistance is difficult. However, we will do our best to ensure fair distribution. Eliminating entry barriers for mining, is one of the goals of this project.


Appendix
--------
 - Block time vs difficulty at first launching on testnet
![blocktime vs difficulty](https://github.com/cryptozeny/difficulty/blob/master/examples/test.Sugarchain(t5)-YP-DS(n510).png)
To keep the block time 5 seconds, DigiShieldSugar adjusts the difficulty level. Unlike the Zcash modification version, we use a moving average of 510 blocks (about 42.5 minutes). It counts from block 1, an adjustment is made at block 511, and the actual control begins at block 512.


Wallet
------
comming soon


CPU miner
---------
comming soon


Pools
-----
comming soon


Explorer
--------
comming soon


If you are interested in the Sugarchain project, come to [Discord](https://discord.gg/rm7HHv6) and please follow us on [Twitter](https://twitter.com/sugarchain_dev).