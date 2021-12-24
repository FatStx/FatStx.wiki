Main Transaction Object Structure:
burnDate: an iso format datetime, taken from Stacks API results.tx.burn_block_time_iso
xactnDirection: "in" or "out"
coinSymbol: ticker symbol, initially targeting support for: STX, MIA, NYC, DIKO, USDA, STSW, xBTC
xactnId: Stacks Transaction ID results.tx.tx_id
coinQuantity: number of coins in the transaction, measured in increments of whole coins
coinPrice: coin price as of the burnDate. Initially will just have a price for each day from CoinGecko or other source if available.
xactnType: a variety of options here TBD. Examples are "Stacking Rewards","CityCoin from mining", etc.
xactnFee: the STX transaction fee for the transaction, 0 if not paid by the targeted wallet
