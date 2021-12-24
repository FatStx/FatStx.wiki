**Possible types of transactions**
* Receive Gift from another individual/entity over a certain threshhold
  * IN: a single asset from another wallet or from a smart contract
  * Probably taxable over a certain amount at FMV of the asset
* Receive payment from another individual/entity for goods or services other than on-chain coins/nfts
  * IN: a single asset from another wallet or from a smart contract
  * Probably taxable as regular income at FMV of the asset
* Receive Mining Rewards from STX or CityCoins mining
  * IN: a single asset from a smart contract or pool wallet (CityCoins,pool,etc)
  * Probably taxable as regular income at FMV of the asset
* Receive Stacking rewards from CityCoins stacking
  * IN: Either just STX or both STX and CityCoin from a smart contract (are there any CityCoins stacking pools where payout might come from wallet?)
  * CityCoin asset returned is probably not taxable
  * STX rewards probably taxable as regular income at FMV of the asset
* Receive Stacking rewards from STX stacking
  * IN: a single asset from a smart contract or pool wallet (CityCoins, Arkadiko, pool, etc)
  * With Arkadiko, it is two transactions, it goes into your wallet and then goes back into the vault.
  * Probably taxable as regular income at FMV of the asset
* Receive DIKO rewards from Arkadiko
  * IN: just DIKO a smart contract
  * Probably taxable as regular income at FMV of the asset
* Receive SXSW rewards from Stackswap
  * IN: just SXSW a smart contract
  * Probably taxable as regular income at FMV of the asset
* Swap of an NFT for one or more coins/NFTs
  * IN: one or more assets or NFTs, from either a wallet or a smart contract
  * OUT: the NFT
  * Incoming is probably not a taxable transaction, just represents an acquisition for which you have to calculate the basis for future disposal
  * Outgoing is probably taxable as capital gain/loss for difference between FMV and the basis of the NFT.
  * Determining FMV may be complicated. It you sold NFT for coin or coins that are publicly traded via exchange or swaps, NFT FMV is probably the FMV of those coins.
* Swap via a DEX, where the full swap is in a single transaction
  * IN: one asset from a smart contract
  * OUT: one asset from a smart contract
  * Incoming is probably not a taxable transaction, just represents an acquisition for which you have to calculate the basis for future disposal
  * Outgoing is probably taxable as capital gain/loss for difference between FMV and the basis of the coin you swapped out.
* Private swap
  * IN: one asset from a wallet (or possibly a smart contract)
  * OUT: one asset from a wallet (or possibly a smart contract)
  * Incoming is probably not a taxable transaction, just represents an acquisition for which you have to calculate the basis for future disposal
  * Outgoing is probably taxable as capital gain/loss for difference between FMV and the basis of the coin you swapped out.
  * Unlike a DEX swap, the IN and OUT likely won't be in the same transaction
* Self Transfer to or from exchange or other wallet
  * IN or OUT: one asset to or from a wallet
  * Probably not a taxable transaction
* Return of STX from Arkadiko vault
  * IN: one asset from smart contract
  * Probably not a taxable transaction
* Mint USDA from Arkadiko vault
  * IN: one asset from smart contract
  * It's a "loan" but IRS may treat it like airdrop/mining regular income. If so, FMV could either be $1 or it could be the price at that time determined by Arkadiko Oracle.
* Burn USDA to pay off Arkadiko vault loan
  * OUT: one asset from a wallet
  * It's in two transactions, one for the original amount and one for the interest
  * The interest represents an expense, though tax treatment of the expense is complicated
  * The full amount of USDA burned represents disposal/sale of the USDA, but FMV will be tough. Arkadiko Oracle history is probably it.
* Stack CityCoins
* Mine CityCoins
* Commit STX to Arkadiko vault
* Give gift
* Pay for non-chain goods or service 
* DIKO committed to governance vote
* Stake DIKO
* Stake LP tokens
* Swap of one or more coins/NFTs for an NFT
* Receive LP token for providing liquidity.
* Provide Liquidity to swap pool
  * OUT: Two coins from wallet
  * IN: LP tokens
  * The coins which go out probably represent a disposal/sale of the coins, so possible cap gain or loss
  * The LP tokens aren't taxable at the time, but their basis will be the FMV at the time. It is difficult to get a historical value for an LP token so it may have to be valued at the FMV of the coins which were put into the pool.
* Return of coins which were put into swap pool
  * IN: Two coins
  * OUT: LP tokens
  * The LP tokens probably represent a sale/disposal at the FMV of the coins received. 
  * The coins probably aren't taxable at the time but their basis will be FMV at the time. NOTE: If the transaction fees received by the pool can be reasonably separated from the coins returned that don't represent the transaction fees, those probably should be treated as income. That is generally going to not be possible though.
* Spend Transaction fees on various smart contract functions
  * OUT: Transaction Fee
  * It might represent an expense, but tax treatment will depend on several factors