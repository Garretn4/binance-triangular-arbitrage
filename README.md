# Market Monitor

I wanted to see if I could buy crypto on one exchange and sell it on another before either one caught on.

The script checks BTC, ETH and SOL against USD on Coinbase and Kraken. It flags when one exchange's bid is higher than the other's ask. It runs once and places no trades.

**Disclaimer** — Unless you have futuristic internet, I wouldn't plan on making any money with this. Even then, what the script calls "Profit" is just the price difference before fees and slippage.

## Run it

```bash
python -m pip install requests
python price_watcher.py
```
