## High Level
The Stacking "back end" consists of two basic functions, which can be called from any sort of front end which can call javascript:
- Pass WalletId and obtain a json file with all transactions for the wallet address from the Stacks API (Hiro, Syvita, etc)
- Pass previously obtain json file in a function which returns a json array with rows with the following columns:
  - round: integer indicating the stacking cycle, begins with 0,
  - startBlock: Stacks Block which represents the start of the cycle,
  - endBlock:  Stacks Block which represents the end of the cycle,
  - endBlockDate: UTC DateTime in ISO format of the end of the cycle, either actual if in the past or estimated if not,
  - stackedCoins: # of coins stacked by the wallet for this cycle,
  - claimedRewards: # of STX rewards claimed by the wallet for this cycle,
  - claimDate: Date rewards claimed bny the wallet for this cycle,
  - canClaimCoin: Empty if no coins are stacked. If coins are stacked, either 'STX+Coin' or 'STX Only'
