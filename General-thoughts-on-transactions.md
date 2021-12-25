**Possible types of transactions**
* Transaction fees on all transactions when paid by the selected wallet
  * OUT: STX Transaction Fees go out to blockchain miners
  * For swap transactions, the fees may reduce the total USD of the proceeds by the fee amount, as they do in typical Buy/Sell transactions. This is not certain, however.
  * In some cases, these fees may be expenses, though IRS is definitely unclear on this point. Example: a fee paid for a mine-many transaction.
  * The fee amount will probably be taxable as capital gain/loss above or below the basis of the STX used for the fees. However, there is an argument to be made that since the STX is treated as if it were "sold" for USD, the proceeds of the transaction fee disposal are adjusted down by the amount of the fee and thus are 0. Note that this will create serious havoc if wash sale rules start applying in 2022.
* Receive Gift from another individual/entity over a certain threshold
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
  * With Arkadiko, it is two transfers within one transaction, it goes into your wallet and then goes back into the vault.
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
  * Not a taxable transaction
* Return of STX from Arkadiko vault
  * IN: one asset from smart contract
  * Probably not a taxable transaction
* Mint USDA from Arkadiko vault
  * IN: one asset from smart contract
  * It's a "loan" but IRS may treat it like airdrop/mining regular income. If so, FMV could either be $1 or it could be the price at that time determined by Arkadiko Oracle.
* Burn USDA to pay off Arkadiko vault loan
  * OUT: one asset from a wallet
  * It's in two transactions, one for the original amount and one for the interest.
  * The interest represents an expense, though tax treatment of the expense is complicated.
  * The full amount of USDA burned could be just treated as paying back loan or it could represent disposal/sale of the USDA. This goes hand in hand with how the Mint USDA transactions are treated. FMV could either be $1 or it could be the price at that time determined by Arkadiko Oracle.
* Stack CityCoins
  * OUT: CityCoin asset from a wallet
  * Probably not a taxable transaction
* Mine CityCoins
  * OUT: STX asset from a wallet
  * Probably taxable as capital gain/loss for difference between FMV and the basis of the STX.
  * Also an expense, though exact tax treatment may vary (business vs hobby, etc)
* Commit STX to Arkadiko vault
  * OUT: STX asset from a wallet
  * Probably not a taxable transaction
* Give gift
  * OUT: one asset from a wallet
  * Probably taxable as capital gain/loss for difference between FMV and the basis of the asset.
* Pay for non-chain goods or service 
  * OUT: one asset from a wallet
  * Probably taxable as capital gain/loss for difference between FMV and the basis of the asset
* DIKO committed to governance vote
  * OUT: DIKO from a wallet
  * Probably not a taxable transaction
* Stake DIKO
  * OUT: DIKO from a wallet
  * IN: stDIKO
  * Outgoing Probably taxable as capital gain/loss for difference between FMV and the basis of the DIKO
  * Incoming probably not taxable, but basis of the stDIKO is probably the FMV of the DIKO that went out
* Unstake DIKO
  * IN: DIKO from a wallet
  * OUT: stDIKO
  * Outgoing Probably taxable as capital gain/loss for difference between FMV and the basis of the stDIKO
  * Incoming not taxable, but basis of the DIKO is probably the FMV of DIKO at the time
* Stake LP tokens
  * OUT: LP Tokens
  * Probably not a taxable transaction
* Unstake LP tokens
  * IN: LP Tokens. Also will get any DIKO staking rewards outstanding
  * LP tokens Probably not a taxable transaction
  * DIKO rewards probably represent regular income at FMV of DIKO. Technically the DIKO is income as of when it was claimable, but since the DIKO rewards increment constantly, that would be impossible to calculate.
* Swap of one or more coins/NFTs for an NFT
  * OUT: one or more assets or NFTs, from either a wallet or a smart contract
  * IN: the NFT
  * Incoming is probably not a taxable transaction, just represents an acquisition for which you have to calculate the basis for future disposal
  * Outgoing is probably taxable as capital gain/loss for difference between FMV and the basis of the assets/NFTs
  * Determining FMV may be complicated if other NFTs were part of the outgoing.
* Provide Liquidity to swap pool
  * OUT: Two coins from wallet
  * IN: LP tokens
  * Outgoing Probably taxable as capital gain/loss for difference between FMV and the basis of the two coins
  * The LP tokens aren't taxable at the time, but their basis will be the FMV at the time. It is difficult to get a historical value for an LP token so it may have to be valued at the FMV of the coins which were put into the pool.
  * A question/challenge on how we output this. There will be two coins going OUT and one (LP token) coming in. Standard format only allows one coin per row going out, which is fine, except valuation of the LP token needs to be based on both coins, which will be hard for end user to derive with the LP token only on a row with one of the coins going OUT.
* Remove liquidity from swap pool
  * IN: Two coins
  * OUT: LP tokens
  * The LP tokens probably taxable as capital gain/loss for difference between FMV and the basis of the two coins. FMV is probably the value of the two coins at this time.
  * The coins probably aren't taxable at the time but their basis will be FMV at the time. NOTE: If the transaction fees received by the pool can be reasonably separated from the coins returned that don't represent the transaction fees, those probably should be treated as income. That is generally going to not be possible though. Effectively you will pay capital gain/loss on the transaction fees when you calculate the gain/loss on the LP tokens.