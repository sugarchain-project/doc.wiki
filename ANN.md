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
 - Stable transaction time: 
   * Even if the hash power suddenly increases, the block time remains 5 seconds. It is against hash attacks.
 - Don't worry about orphan blocks: 
   * The average orphan rate is under 3% and no problem occurs.


Perfect block reward halving
----------------------------
 - Halving is everything: 
   * Bitcoin is valuable because its total supply has been strictly limited, unlike traditional currencies. 
   * This total supply is controlled only by that halving, nothing else. 
   * We made this halving more accurate and better.
 - Block reward: 
   * The block reward should be to a _power of two_, so that it halves correctly. 
   * Formula: `2^32/100000000 = 42.94967296 SUGAR`
 - Halving schedule: 
   * Interval is every `12500000 blocks (5^8*32)` which is about 2 years (exactly 1.9818619989852864... years). 
   * The total number of times halving will occur is `33 times`, in a time frame of `66 years`.
 - Total supply: 
   * `1073741824 SUGAR` in theory and `1073741823.875 SUGAR` in actual. 
   * The difference is `0.125 SUGAR`. One Satoshi (0.00000001) limitation makes this difference. This number is meaningful in a way that `1 GB = 1073741824 Byte (2^30)`.
   * The total supply of Sugarchain is about `51 times` greater than Bitcoin.
- Halving Chart: ![Halving Chart](https://github.com/sugarchain-project/website/blob/master/image/halving_chart.png)
- Halving Table: ![Halving Table](https://github.com/sugarchain-project/website/blob/master/image/halving_table.png)


one-CPU-one-vote
----------------
> "31/Oct/2008 Proof-of-work is essentially one-CPU-one-vote" 

**Satoshi Nakamoto talked about the importance of decentralized mining in his whitepaper. We wanted to create a blockchain that anyone can mine easily without any entry barriers.**
 - CPU mining only
   - YespowerSugar (based on Yespower 1.0.1) is only for Sugarchain, not compatible with other Yespower coins.
   - The minimum difficulty (powlimit) is set low enough for two reasons. The first is to handle fast block time; The second is to allow mining on slow CPUs.
 - Mining efficiency: 
   - According to the test results, the most efficient is using 8 threads on a single CPU.
   - YespowerSugar is more suitable for older CPUs, because it is essentially a multi-threading resistor. Suitable for smartphones and raspberrypi.
 - NO GPU: GPU mining is not possible.
 - NO ASIC: ASIC mining is not possible.


Other advantages
----------------
 - Native segwit (Bech32) address built-in by default: Starting with `sugar1q...`
 - Fast blockchain synchronization; Using sha256d algorithm in header indexing, the initial synchronization speed is as fast as Litecoin.


FAQ
---
 - Disk space requirements: 
   * Blockchain size growth is around `10 MB per 1 day` and 3.65 GB per year.
 - Network rules: 
   * To prevent fraud and timestamp attacks, nodes should be within `70 seconds` of accurate internet time. Or it will be banned.
 - Selfish mining & time warp attack: 
   * Fraud techniques for manipulating timestamps are already known. We use a future time limit (FTL) to prevent this attack. Blocks that differ `60 seconds` or more from the current head will be banned. (credit: zawy12)


Appendix
--------
 - Block time vs difficulty at first launching on testnet 
   * To keep the block time 5 seconds, SugarShield-N510 adjusts the difficulty level. Unlike the Zcash's modification version, we use a moving average of `510 blocks` (about 42.5 minutes). It counts from block 1, an adjustment is made at block 511, and the actual control begins at block 512. [(log: time-diff)](https://github.com/cryptozeny/difficulty/blob/master/examples-ANN/main.Sugarchain(t5)-YP-DS(n510)-13536.log)
   * ![blocktime vs difficulty](https://github.com/cryptozeny/difficulty/blob/master/examples/test.Sugarchain(t5)-YP-DS(n510).png)

 - Nonce distribution at first launching on testnet 
   * The nonce is randomly well distributed. Difficulty changes but no bias. [(log: nonce-diff)](https://github.com/cryptozeny/difficulty/blob/master/examples-ANN/NONCE-main.Sugarchain(t5)-YP-DS(n510)-13548.log)
   * ![nonce vs difficulty](https://github.com/cryptozeny/difficulty/blob/master/examples/NONCE-test.Sugarchain(t5)-YP-DS(n510).png?raw=true)


Wallet
------
Generate blocks in debug console (bech32 address recommended)
```
getnewaddress
> sugar1q...
generatetoaddress 1 sugar1q...
```
 - Win64: https://github.com/sugarchain-project/sugarchain/releases/download/release-0.16.3.21rc1/sugarchain-0.16.3.21rc1-win64-setup-unsigned.exe
- Win32: coming soon 
- Linux64: https://github.com/sugarchain-project/sugarchain/releases/download/release-0.16.3.21rc1/sugarchain-0.16.3.21rc1-x86_64-linux-gnu.tar.gz
- Linux32: coming soon
- OSX: https://github.com/sugarchain-project/sugarchain/releases/download/release-0.16.3.21rc1/sugarchain-0.16.3.21rc1-osx-unsigned.dmg
- ARM64: https://github.com/sugarchain-project/sugarchain/releases/download/release-0.16.3.21rc1/sugarchain-0.16.3.21rc1-aarch64-linux-gnu.tar.gz
- ARM32: coming soon
- Source: coming soon

CPU miner
---------
Bech32 address is by default and strongly recommended. `-t1` uses 1 thread. If you want more hash, increase this number.
- **cpuminer-opt-sugarchain**: https://github.com/cryptozeny/cpuminer-opt-sugarchain/releases/latest
- Solo mining: We strongly recommend solo mining for decentralization.
  1. Make a file `sugarchain.conf`
  ```
  server=1
  rpcuser=username
  rpcpassword=password
  rpcallowip=127.0.0.1
  ```
  2. Restart your Yumekawa wallet
  3. Run cpuminer-opt-sugarchain (RPC=`34229`, testnet5 RPC=`44229`, regtest RPC=`45339`)
  ```bash
  ./cpuminer -a yespower -o http://localhost:34229 --no-longpoll -u username -p password --coinbase-addr=sugar1q... -t1
  ```
  * Detailed solo mining tutorials:
    - Windows: https://forum.sugarchain.org/d/9-solo-mining-on-windows
    - Linux: https://forum.sugarchain.org/d/20-solo-mining-on-linux
    - OSX: comming soon
    - Linux Server/VPS: https://forum.sugarchain.org/d/25-solo-mining-on-linux-server-vps
- Pool mining:
```bash
./cpuminer -a yespower -o stratum+tcp://POOL_ADDRESS:PORT -u sugar1q... -t1
```


Pools
-----
 Please contact us if you have a new mining pool.
- 1pool@tokyo: https://1pool.sugarchain.org
- 2pool@tokyo: https://2pool.sugarchain.org
- 52hash@china: http://sugar.52hash.com
- rplant@moscow: https://pool.rplant.xyz
- happysensor@korea: http://pool.happysensor.xyz
- hashpex@USA: http://hashpex.com
- skypool@global: https://sugar.skypool.co


Explorer
--------
- 1explorer: https://1explorer.sugarchain.org
- 2explorer: comming soon
- trezor blockbook: https://sugarchain-blockbook.ilmango.work/blocks


Exchanges
---------
- EX4ANGE (by DobroFenix & Tesla)
  * SUGAR-DOGE: https://ex4ange.org/?SUGAR-DOGE
  * SUGAR-BTC: https://ex4ange.org/?SUGAR-BTC


Community
---------
- Discord: https://discord.gg/5fvpTdk
- Forum: https://forum.sugarchain.org
- Bitcointalk: https://bitcointalk.org/index.php?topic=5177722.0
- Telegram: https://t.me/sugarchain
- Twitter: https://twitter.com/sugarchain_dev


License
-------
Sugarchain Yumekawa is released under the terms of the MIT license. See [COPYING](COPYING) for more
information or see https://opensource.org/licenses/MIT.
- Copyright (c) 2009-2010 Satoshi Nakamoto
- Copyright (c) 2009-2018 The Bitcoin Core developers
- Copyright (c) 2013-2019 Alexander Peslyak - Yespower 1.0.1
- Copyright (c) 2016-2018 The Zcash developers - DigiShieldZEC
- Copyright (c) 2018-2019 The Sugarchain developers