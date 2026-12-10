# 📈 Trading Bot — Live Portfolio Report

**Last updated:** 2026-12-10 20:47 IST

> ⚠️ **PAPER TRADING ONLY — No real money at risk**

## 💰 Portfolio Summary
| Metric | Value |
|---|---|
| Starting Capital | ₹100,000.00 |
| Current Value | ₹103,220.74 |
| Cash Available | ₹14,859.54 |
| Total P&L | 🟢 ₹+3,220.74 (+3.22%) |
| Drawdown from Peak | 🟢 -3.22% |

## 📂 Open Positions
| Stock | Qty | Entry | Stop | Target | Est. Value |
|---|---|---|---|---|---|
| AXISBANK | 11 | ₹1388.60 | ₹1413.87 | ₹1558.95 | ₹15,274.60 |
| HDFCBANK | 18 | ₹850.30 | ₹844.77 | ₹948.25 | ₹15,305.40 |
| ICICIBANK | 9 | ₹1661.00 | ₹1616.51 | ₹1851.57 | ₹14,949.00 |
| SBIN | 13 | ₹1126.90 | ₹1098.53 | ₹1257.31 | ₹14,649.70 |
| BAJFINANCE | 14 | ₹1060.50 | ₹1058.17 | ₹1205.58 | ₹14,847.00 |
| TCS | 5 | ₹2667.10 | ₹2612.21 | ₹3067.24 | ₹13,335.50 |

## 📋 Trade History (98 closed | Win rate 35% | Total P&L ₹+3,220.74)
| Time | Action | Stock | Qty | Price | P&L | Reason |
|---|---|---|---|---|---|---|
| 2026-12-08 14:55 | 🟢 BUY | TCS | 5 | ₹2667.10 | — |  |
| 2026-12-08 14:55 | 🔴 SELL | KOTAKBANK | 31 | ₹518.80 | ₹+582.80 | trailing_stop |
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

---
**Strategy:** Supertrend + RSI + MACD + ATR trailing stops + Support/Resistance

**Risk controls:** ATR stop loss | Trailing stops | 12% drawdown circuit breaker | 2% risk per trade

*Runs every 30 min on weekdays 9:15 AM – 3:30 PM IST via GitHub Actions*