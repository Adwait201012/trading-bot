# 📈 Trading Bot — Live Portfolio Report

**Last updated:** 2026-12-07 23:17 IST

> ⚠️ **PAPER TRADING ONLY — No real money at risk**

## 💰 Portfolio Summary
| Metric | Value |
|---|---|
| Starting Capital | ₹100,000.00 |
| Current Value | ₹102,637.94 |
| Cash Available | ₹12,112.24 |
| Total P&L | 🟢 ₹+2,637.94 (+2.64%) |
| Drawdown from Peak | 🟢 -2.64% |

## 📂 Open Positions
| Stock | Qty | Entry | Stop | Target | Est. Value |
|---|---|---|---|---|---|
| AXISBANK | 11 | ₹1388.60 | ₹1413.87 | ₹1558.95 | ₹15,274.60 |
| KOTAKBANK | 31 | ₹500.00 | ₹519.87 | ₹554.60 | ₹15,500.00 |
| HDFCBANK | 18 | ₹850.30 | ₹842.93 | ₹948.25 | ₹15,305.40 |
| ICICIBANK | 9 | ₹1661.00 | ₹1613.11 | ₹1851.57 | ₹14,949.00 |
| SBIN | 13 | ₹1126.90 | ₹1093.09 | ₹1257.31 | ₹14,649.70 |
| BAJFINANCE | 14 | ₹1060.50 | ₹1028.68 | ₹1205.58 | ₹14,847.00 |

## 📋 Trade History (97 closed | Win rate 34% | Total P&L ₹+2,637.94)
| Time | Action | Stock | Qty | Price | P&L | Reason |
|---|---|---|---|---|---|---|
| 2026-12-07 20:13 | 🟢 BUY | BAJFINANCE | 14 | ₹1060.50 | — |  |
| 2026-12-07 20:13 | 🟢 BUY | SBIN | 13 | ₹1126.90 | — |  |
| 2026-12-07 20:13 | 🔴 SELL | INFY | 13 | ₹1171.30 | ₹+309.40 | trailing_stop |
| 2026-12-07 20:13 | 🔴 SELL | TCS | 6 | ₹2546.00 | ₹-40.20 | trailing_stop |
| 2026-12-04 06:21 | 🟢 BUY | ICICIBANK | 9 | ₹1661.00 | — |  |
| 2026-12-04 06:21 | 🔴 SELL | BAJFINANCE | 14 | ₹1057.60 | ₹-390.60 | trailing_stop |
| 2026-12-02 06:53 | 🟢 BUY | INFY | 13 | ₹1147.50 | — |  |
| 2026-12-02 06:53 | 🟢 BUY | HDFCBANK | 18 | ₹850.30 | — |  |
| 2026-12-02 06:53 | 🔴 SELL | HCLTECH | 11 | ₹1391.00 | ₹-364.10 | trailing_stop |
| 2026-12-02 06:53 | 🔴 SELL | INFY | 13 | ₹1147.50 | ₹-49.40 | trailing_stop |
| 2026-12-02 04:22 | 🟢 BUY | TCS | 6 | ₹2552.70 | — |  |
| 2026-12-02 04:22 | 🟢 BUY | BAJFINANCE | 14 | ₹1085.50 | — |  |
| 2026-12-02 04:22 | 🔴 SELL | BAJAJFINSV | 8 | ₹1819.80 | ₹-233.60 | trailing_stop |
| 2026-12-02 04:22 | 🔴 SELL | TCS | 6 | ₹2552.70 | ₹+212.40 | trailing_stop |
| 2026-11-30 19:13 | 🟢 BUY | HCLTECH | 11 | ₹1424.10 | — |  |

---
**Strategy:** Supertrend + RSI + MACD + ATR trailing stops + Support/Resistance

**Risk controls:** ATR stop loss | Trailing stops | 12% drawdown circuit breaker | 2% risk per trade

*Runs every 30 min on weekdays 9:15 AM – 3:30 PM IST via GitHub Actions*