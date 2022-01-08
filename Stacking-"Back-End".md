## High Level
The Stacking "back end" consists of two basic functions, which can be called from any sort of front end which can call javascript:
1. Pass WalletId and obtain a json file with all transactions for the wallet address from the Stacks API (Hiro, Syvita, etc)
2. Pass previously obtained json file along with the desired coin symbol into a function which returns a json array with rows with the following columns:
    - round: integer indicating the stacking cycle, begins with 0,
    - startBlock: Stacks Block which represents the start of the cycle,
    - endBlock:  Stacks Block which represents the end of the cycle,
    - endBlockDate: UTC DateTime in ISO format of the end of the cycle, either actual if in the past or estimated if not,
    - stackedCoins: # of coins stacked by the wallet for this cycle,
    - claimedRewards: # of STX rewards claimed by the wallet for this cycle,
    - claimDate: Date rewards claimed bny the wallet for this cycle,
    - canClaimCoin: Empty if no coins are stacked. If coins are stacked, either 'STX+Coin' or 'STX Only'

## Files
### Files Which need to be imported or included by the caller
* https://github.com/StacksBoard/StacksBoard/blob/dbd83513548e550871e9cd00a3e4c282d776b824/src/api/stxapicalls.js
  * Step 1 above should call `await processAllXactnWithTransfersApiPages(walletId)` from this file
* https://github.com/StacksBoard/StacksBoard/blob/dbd83513548e550871e9cd00a3e4c282d776b824/src/bl/convertstackingjsontooutputarray.js
### City Arrays
* Located at https://github.com/StacksBoard/StacksBoard/tree/main/src/bo/cityarrays
* These are used only internally by the two files mentioned above
* There is one for each city. When one is added, it needs to be added to the if statement in the getStackingListArray method in convertstackingjsontooutputarray.js
* From time to time they should be updated to hardcode past dates (reduces API calls) or add future cycles