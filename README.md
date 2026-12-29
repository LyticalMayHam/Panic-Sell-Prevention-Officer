# Panic-Sell-Prevention-Officer
A single-file Python dashboard for trading INR coins on CoinDCX with take-profit, stop-loss and a "core holdings" rule. Standard library only. Paper mode for testing. Use at your own risk.
Panic-Sell-Prevention-Officer is a single-file Python bot with a web dashboard. It watches the coins you hold on CoinDCX, sells them at your take-profit or stop-loss, and never touches your core holdings. It can place real orders, so start in paper mode.
Steps to use it (paste into the README):

Install Python 3.9 or newer. No extra packages are needed.
Download the repo, or run git clone with your repo URL.
In CoinDCX, create an API key with trading permission only. Leave withdrawal off, and bind the key to your IP if you can.
Run python coindcx_dashboard.py and open the dashboard page in your browser.
Paste the API key and secret into the Control Center. They are saved only on your computer, in coindcx_keys.json, which Git ignores.
Stay in paper mode until you've tested it. Switch to live only when you're ready.
Check the first live sale against your CoinDCX app.
