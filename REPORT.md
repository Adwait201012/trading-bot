# 📈 Trading Bot — Live Portfolio Report

**Last updated:** 2026-12-03 10:38 IST

> ⚠️ **PAPER TRADING ONLY — No real money at risk**

## 💰 Portfolio Summary
| Metric | Value |
|---|---|
| Starting Capital | ₹100,000.00 |
| Current Value | ₹102,759.34 |
| Cash Available | ₹11,248.64 |
| Total P&L | 🟢 ₹+2,759.34 (+2.76%) |
| Drawdown from Peak | 🟢 -2.76% |

## 📂 Open Positions
| Stock | Qty | Entry | Stop | Target | Est. Value |
|---|---|---|---|---|---|
| AXISBANK | 11 | ₹1388.60 | ₹1375.56 | ₹1558.95 | ₹15,274.60 |
| KOTAKBANK | 31 | ₹500.00 | ₹504.11 | ₹554.60 | ₹15,500.00 |
| BAJFINANCE | 14 | ₹1085.50 | ₹1058.37 | ₹1229.04 | ₹15,197.00 |
| TCS | 6 | ₹2552.70 | ₹2464.28 | ₹2928.01 | ₹15,316.20 |
| HDFCBANK | 18 | ₹850.30 | ₹840.50 | ₹948.25 | ₹15,305.40 |
| INFY | 13 | ₹1147.50 | ₹1132.28 | ₹1325.43 | ₹14,917.50 |

## 📋 Trade History (94 closed | Win rate 34% | Total P&L ₹+2,759.34)
| Time | Action | Stock | Qty | Price | P&L | Reason |
|---|---|---|---|---|---|---|
| 2026-12-02 06:53 | 🟢 BUY | INFY | 13 | ₹1147.50 | — |  |
| 2026-12-02 06:53 | 🟢 BUY | HDFCBANK | 18 | ₹850.30 | — |  |
| 2026-12-02 06:53 | 🔴 SELL | HCLTECH | 11 | ₹1391.00 | ₹-364.10 | trailing_stop |
| 2026-12-02 06:53 | 🔴 SELL | INFY | 13 | ₹1147.50 | ₹-49.40 | trailing_stop |
| 2026-12-02 04:22 | 🟢 BUY | TCS | 6 | ₹2552.70 | — |  |
| 2026-12-02 04:22 | 🟢 BUY | BAJFINANCE | 14 | ₹1085.50 | — |  |
| 2026-12-02 04:22 | 🔴 SELL | BAJAJFINSV | 8 | ₹1819.80 | ₹-233.60 | trailing_stop |
| 2026-12-02 04:22 | 🔴 SELL | TCS | 6 | ₹2552.70 | ₹+212.40 | trailing_stop |
| 2026-11-30 19:13 | 🟢 BUY | HCLTECH | 11 | ₹1424.10 | — |  |
| 2026-11-30 19:13 | 🔴 SELL | HCLTECH | 10 | ₹1424.10 | ₹+0.00 | trailing_stop |
| 2026-11-27 13:08 | 🟢 BUY | HCLTECH | 10 | ₹1424.10 | — |  |
| 2026-11-27 13:08 | 🟢 BUY | INFY | 13 | ₹1151.30 | — |  |
| 2026-11-27 13:08 | 🟢 BUY | BAJAJFINSV | 8 | ₹1849.00 | — |  |
| 2026-11-27 13:08 | 🟢 BUY | KOTAKBANK | 31 | ₹500.00 | — |  |
| 2026-11-27 13:08 | 🔴 SELL | BAJFINANCE | 14 | ₹1080.00 | ₹-217.00 | trailing_stop |

---
**Strategy:** Supertrend + RSI + MACD + ATR trailing stops + Support/Resistance

**Risk controls:** ATR stop loss | Trailing stops | 12% drawdown circuit breaker | 2% risk per trade

*Runs every 30 min on weekdays 9:15 AM – 3:30 PM IST via GitHub Actions*