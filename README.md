# NSE Stock Screener (Multi-Filter) 📈

A powerful command-line stock screener for **NSE (National Stock Exchange of India)** that fetches live market data and filters stocks based on multiple criteria — sector, P/E ratio, price change, volume surge, and 52-week proximity.

No API key needed. Uses NSE's public web APIs directly.

---

## Features

- 🔍 **Multi-filter screening** — combine any number of filters
- 📊 **Sector-wise filtering** — IT, Bank, Pharma, Auto, FMCG, Metal, Realty, and more
- 📈 **Volume surge detection** — find stocks with unusual volume activity
- 🎯 **52-week high/low proximity** — breakout and reversal candidates
- 💹 **P/E ratio filter** — value vs. growth screening
- 💰 **Price range filter** — filter by LTP
- 🖥️ **Interactive mode** — guided filter selection if no flags are passed
- 📁 **CSV export** — save results to file

---

## Installation

```bash
git clone https://github.com/thekrishnasoni/nse_stock_screener.git
cd nse_stock_screener
pip install -r requirements.txt
```

---

## Usage

### Interactive Mode (no arguments)
```bash
python screener.py
```
You will be guided through filter selection step by step.

### Command-Line Filters

```bash
# Screen IT sector stocks
python screener.py --sector IT

# Top gainers today (> +2%)
python screener.py --min-change 2.0

# Top losers today (< -2%)
python screener.py --max-change -2.0

# Value stocks with P/E between 5 and 20
python screener.py --min-pe 5 --max-pe 20

# Stocks with volume surge (2x median volume)
python screener.py --volume-surge 2.0

# Stocks near 52-week HIGH (potential breakout)
python screener.py --near-52w-high

# Stocks near 52-week LOW (potential reversal)
python screener.py --near-52w-low

# Combine multiple filters
python screener.py --sector BANK --min-change 1.0 --max-pe 15

# Export results to CSV
python screener.py --sector IT --export it_stocks.csv
```

---

## Available Sectors

| Keyword | NSE Index |
|---------|-----------|
| IT | NIFTY IT |
| BANK | NIFTY BANK |
| PHARMA | NIFTY PHARMA |
| AUTO | NIFTY AUTO |
| FMCG | NIFTY FMCG |
| METAL | NIFTY METAL |
| REALTY | NIFTY REALTY |
| ENERGY | NIFTY ENERGY |
| INFRA | NIFTY INFRASTRUCTURE |
| MEDIA | NIFTY MEDIA |
| PSU | NIFTY PSU BANK |
| FINANCE | NIFTY FINANCIAL SERVICES |

---

## Sample Output

```
======================================================================
  📊  Sector: IT | Chg≥1.0%  —  4 stock(s) matched
  🕐  22 Jun 2026, 10:00 AM
======================================================================
╭────────────┬──────────────┬────────┬───────┬─────────────┬──────────────┬─────────────┬────────────╮
│ Symbol     │   LTP (₹)    │  Chg%  │  P/E  │    Volume   │  52W High    │  52W Low    │ Value (Cr) │
├────────────┼──────────────┼────────┼───────┼─────────────┼──────────────┼─────────────┼────────────┤
│ INFY       │ ₹1,842.50    │ ▲ 2.3% │ 26.40 │ 4,521,300   │ ₹1,950.00   │ ₹1,351.00  │   834.5    │
│ WIPRO      │ ₹560.75      │ ▲ 1.5% │ 21.10 │ 3,201,700   │ ₹612.00     │ ₹390.00    │   179.5    │
╰────────────┴──────────────┴────────┴───────┴─────────────┴──────────────┴─────────────┴────────────╯
```

---

## Disclaimer

> **For educational and research purposes only.**
> This tool uses NSE public web APIs which may have data delays.
> Do not use for real-time trading decisions.

---

## Author

**Krishna Soni** · [@thekrishnasoni](https://github.com/thekrishnasoni)
