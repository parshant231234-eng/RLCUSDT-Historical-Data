# RLCUSDT 1-Minute Historical Kline Dataset

An institutional-grade, open-source archive of cleaned, standardized, and validated **1-minute intraday historical kline data** for **RLCUSDT** (Binance Spot).

---

## 📊 Dataset Specifications
- **Symbol:** `RLCUSDT`
- **Market:** Binance Spot
- **Timeframe:** 1 Minute (`1m`)
- **Total Months:** `86` months
- **Total Candles:** `3,708,254` 1-minute candles
- **Historical Range:** `2019-11-14 03:00:00` to `2026-12-05 23:59:00` (UTC)
- **Schema:** `timestamp, datetime_utc, open, high, low, close, volume, quote_volume, trade_count, taker_buy_volume, taker_buy_quote_volume`

---

## 🏛️ Directory Hierarchy
```text
RLCUSDT-Historical-Data/
├── README.md
└── 1m/
    └── <YYYY>/
        └── <MM>/
            └── RLCUSDT_1m_<YYYY-MM>.csv
```

---

## ⚡ 1-Line Pandas Stream Loader
Load any month directly from GitHub's raw CDN without cloning the repository:

```python
import pandas as pd

url = "https://raw.githubusercontent.com/parshant231234-eng/RLCUSDT-Historical-Data/main/1m/2026/12/RLCUSDT_1m_2026-12.csv"
df = pd.read_csv(url)
print(df.head())
```
