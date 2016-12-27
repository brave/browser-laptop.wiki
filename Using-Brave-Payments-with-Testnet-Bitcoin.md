## Testing Brave Payments with Testnet Bitcoin (out-of-date)
**Warning: This page is out of date. The ledger server needs updates to support testnet again, I think -- maybe very small.**

### Why
While testing/developing for Brave Payments, one must buy at least $5 of Bitcoin to get started. 
Every time browsing data is updated with the Ledger server, >= $5 of Bitcoin must be contributed again.

**OR you can use testnet Bitcoin**, which can be obtained on demand from a testnet faucet! (no signing up with Coinbase etc.)

This saves time and money for those who want to contribute to Brave Ledger development.

(Also, devs will probably feel a LOT more comfortable sharing their Ledger data files and debug logs if they don't have to scrub real BTC wallet info.)


### Quickstart

In one line, just define the ENV variables `BRAVE_USER_DATA_DIR`and `LEDGER_SERVER_URL` to point to TESTNET specific values and run Brave:
```
NODE_ENV=development BRAVE_USER_DATA_DIR=$TESTNET_DATA_DIR LEDGER_SERVER_URL=$TESTNET_LEDGER_SERVER_URL npm run start
```


Breaking this into a few steps and giving suggested values:
```
 # point Brave at Ledger data directory **just for testnet data**
export TESTNET_DATA_DIR="~/.config/brave-testnet"
mkdir $TESTNET_DATA_DIR

 # define a Ledger server pointed at Bitcoin Testnet, e.g. mine at `ledger-testnet.entropi.info` (NO LONGER AVAILABLE)
export TESTNET_LEDGER_SERVER_URL="http://ledger-testnet.entropi.info" # NO LONGER AVAILABLE

 # run Brave pointing at **TESTNET data directory** and **TESTNET ledger server**
NODE_ENV=development BRAVE_USER_DATA_DIR=$TESTNET_DATA_DIR LEDGER_SERVER_URL=$TESTNET_LEDGER_SERVER_URL npm run start
```

Then:

 - Open Preferences->Payments
 - Wait for Wallet to be created
 - Grab your wallet address (from Add Funds)
 - Visit a testnet faucet (I recommend: https://testnet.manu.backend.hamburg/faucet)
 - Transfer the testnet bitcoin to your address

Animation:
![Brave_with_testnet_coin_example](https://cloud.githubusercontent.com/assets/6969859/18813854/935e4870-82bd-11e6-830a-6fedef043faf.gif)