**This wiki became obsolete due to the recent ledger updates.**

## Generating simulated Brave Payments data for testing

### Simulated Browsing History
**depends on code in PR #4714: https://github.com/brave/browser-laptop/pull/4714 **

#### What
How to generate a browsing history for testing Brave Payments so you do not need to browse pages to test it.

#### Steps
- Clear Brave user data (`npm run clean userData`)
- Run Brave, enable Payments
- Observe empty synopsis table (no publishers listed)
- In a terminal, run `npm run add-simulated-synopsis-visits`
- Back in Brave, toggle Payments
- Observe Synopsis table is populated with random Publishers with random visit counts and durations

#### Illustration
![add_synopsis_visits gif final](https://cloud.githubusercontent.com/assets/6969859/19314105/c5748016-904d-11e6-826e-dc4569cf585b.gif)


### Simulated Payment History

#### What
How to generate a simulated Payment History, allowing testing of features (e.g. **Payment History** or **Payment Receipt export**) that depend on transactions without spending BTC or waiting.


#### Steps
1. Clear user data (`npm run clean userData`)
2. Start Brave
3. Enable Brave Payments
4. Observe no transactions, empty wallet, Payment History link is **unavailable**
5. Run `npm run add-simulated-payment-history` 
6. Switch to Brave and Toggle Payments
7. Observe Payment History link is available
8. Open Payment History.
9. Observe 10 months of randomized Payments data
10. Open `/\<UserDataPath\>/ledger-state.json` and confirm transactions are present


#### Illustration
(Please forgive the bits of the GIF where I am just highlighting the raw generated data in Emacs, that is for those who are interested in what data looks like, in `ledger-state.json`.
You only have to run `npm run add-simulated-payment-history`, not do any other emacs/terminal-fu, I promise! :-) )
![simulated_payments_history_script](https://cloud.githubusercontent.com/assets/6969859/19253896/3f6fcc46-8f03-11e6-8c9d-30db1c8dc060.gif)