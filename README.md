# NEPSE Raw Floorsheet Dataset (Nepal Stock Exchange Historical CSV Archive)

[![Live NEPSE Floorsheet](https://img.shields.io/badge/Live%20Floorsheet-nepalisharemarket.com-16a34a?style=flat-square)](https://www.nepalisharemarket.com/floorsheet)
[![NEPSE Live App](https://img.shields.io/badge/Android%20App-NEPSE%20Live-111827?style=flat-square)](https://www.nepalisharemarket.com/download)
[![Format](https://img.shields.io/badge/Format-Monthly%20CSV%20(Git%20LFS)-2563eb?style=flat-square)](#dataset-structure)
[![Updated](https://img.shields.io/badge/Updated-Daily%20via%20GitHub%20Actions-f59e0b?style=flat-square)](#automated-updates)

Open historical and daily **Nepal Stock Exchange (NEPSE) raw floorsheet CSV dataset** containing trade-by-trade buyer broker, seller broker, symbol, quantity, execution rate, and transaction amount across listed NEPSE equities, mutual funds, and debentures.

Maintained by **[Nepali Share Market (NEPSE Live)](https://www.nepalisharemarket.com)** for quantitative finance research, broker accumulation analysis, machine learning experiments, and Nepali capital-market education.

> **Looking for live interactive floorsheet filtering without writing code?**
> Use our free real-time **[NEPSE Live Floorsheet Viewer](https://www.nepalisharemarket.com/floorsheet)** or **[Live NEPSE Market Screener](https://www.nepalisharemarket.com/live-market)**.

---

## Dataset Coverage & Structure

Monthly CSV files are stored under `data/` using **Git LFS**:

```text
data/
├── 2025_05_floorsheet.csv
├── 2025_06_floorsheet.csv
├── ...
├── 2026_11_floorsheet.csv
└── 2026_12_floorsheet.csv   # Auto-updated on NEPSE trading days (Sun–Thu)
```

### CSV Schema

Each row represents a single matched trade on the Nepal Stock Exchange (NEPSE):

| Column | Type | Description |
|---|---|---|
| `Date` | `YYYY-MM-DD` | NEPSE trading date |
| `S.N.` | `int` | Serial number within the daily floorsheet |
| `Transact. No.` | `string` | Unique NEPSE contract / transaction identifier |
| `Symbol` | `string` | Listed NEPSE stock ticker (e.g., `NABIL`, `HRL`, `SHIVM`, `NICA`) |
| `Buyer` | `int` | Buying stockbroker number (1–101) |
| `Seller` | `int` | Selling stockbroker number (1–101) |
| `Quantity` | `int` | Number of shares (kitta) traded |
| `Rate` | `float` | Execution price per share in NPR |
| `Amount` | `float` | Total transaction value in NPR (`Quantity × Rate`) |

---

## Quick Start (Python / Pandas)

Because the CSV files are tracked with **Git LFS**, make sure Git LFS is installed before cloning:

```bash
git lfs install
git clone https://github.com/rohanbuild/Raw_Floorsheet.git
cd Raw_Floorsheet
```

### Example: Top Net Buying Brokers for a NEPSE Stock

```python
import pandas as pd

df = pd.read_csv("data/2026_12_floorsheet.csv")
df["Quantity"] = pd.to_numeric(df["Quantity"], errors="coerce").fillna(0)
df["Amount"] = pd.to_numeric(df["Amount"], errors="coerce").fillna(0)

# Filter for a specific stock symbol (e.g., NABIL)
stock = df[df["Symbol"] == "NABIL"]

buys = stock.groupby("Buyer")["Quantity"].sum()
sells = stock.groupby("Seller")["Quantity"].sum()
net_holding = (buys.sub(sells, fill_value=0)).sort_values(ascending=False)

print("Top 10 Net Buying Brokers for NABIL:")
print(net_holding.head(10))
```

---

## Useful Free NEPSE Tools & Research Guides

Built and maintained alongside this dataset by **[Nepali Share Market](https://www.nepalisharemarket.com)**:

- **[NEPSE Live Floorsheet](https://www.nepalisharemarket.com/floorsheet)** — Real-time daily broker buy/sell filter and bulk transaction tracker.
- **[NEPSE Live Market & Stock Screener](https://www.nepalisharemarket.com/live-market)** — Live LTP, turnover, 52-week high/low, and sector sub-indices.
- **[NEPSE TMS Login Directory (All 92 Verified Brokers)](https://www.nepalisharemarket.com/tms-login)** — Official login URLs for Standard NEPSE TMS (72), ATrad OMS (18), and Naasa X (#58).
- **[NEPSE TMS, ATrad, Collateral & EDIS Complete Guide](https://www.nepalisharemarket.com/news/general/nepse-tms-login-atrad-collateral-edis-guide-2026)** — Step-by-step handbook for secondary trading and avoiding the 20% EDIS closeout fine.
- **[NEPSE Share Calculator (SEBON Fees & CGT)](https://www.nepalisharemarket.com/share-calculator-nepal)** — Exact brokerage, SEBON fee, DP charge, WACC, and 5%/7.5% Capital Gains Tax math.
- **[Nepal Mutual Fund SIP Calculator](https://www.nepalisharemarket.com/sip-calculator-nepal)** — Compounding return projections for NIBL, Nabil, Siddhartha, NMB, Kumari, and NIC Asia SIPs.
- **[NEPSE Live Android App](https://www.nepalisharemarket.com/download)** — Offline portfolio, live market alerts, MeroShare IPO results, and Paper Trading.

---

## Automated Updates

This repository is updated automatically via GitHub Actions (`.github/workflows/daily_scrape.yml`) on active NEPSE trading days (**Sunday–Thursday**).

---

## Citation

If you use this NEPSE floorsheet dataset in a research paper, university thesis, blog post, or ML project, please credit:

```bibtex
@dataset{poudel_nepse_raw_floorsheet,
  author       = {Rohan Poudel},
  title        = {NEPSE Raw Floorsheet Historical CSV Dataset},
  year         = {2026},
  publisher    = {Nepali Share Market},
  url          = {https://www.nepalisharemarket.com/floorsheet},
  howpublished = {\url{https://github.com/rohanbuild/Raw_Floorsheet}}
}
```

---

## Disclaimer

This dataset is provided strictly for **educational, academic, and quantitative research purposes**. It does not constitute financial or investment advice. Always verify official trading records with the Nepal Stock Exchange (NEPSE) and SEBON-licensed stockbrokers.
