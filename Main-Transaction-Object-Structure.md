* burnDate: an iso format datetime, taken from Stacks API results.tx.burn_block_time_iso
* inAmount: Amount of coin going into the wallet
* inSymbol: ticker symbol of coin going into wallet
* outAmount: Amount of coin going out of the wallet
* outSymbol: ticker symbol of coin going out of wallet 
* xactnFee: the STX transaction fee for the transaction, 0 if not paid by the selected wallet
* inCoinPrice: coin price of incoming coin as of the burnDate. Initially will just have a price for each day from CoinGecko or other source if available.
* outCoinPrice: coin price of outgoing coin as of the burnDate. Initially will just have a price for each day from CoinGecko or other source if available.
* xactnFeeCoinPrice: coin price of STX as of the burnDate. Initially will just have a price for each day from CoinGecko or other source if available.
* xactnType: a variety of options here TBD. Examples are "Stacking Rewards","CityCoin from mining", etc.
* xactnId: Stacks Transaction ID results.tx.tx_id