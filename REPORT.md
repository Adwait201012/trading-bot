# 📈 Trading Bot — Live Portfolio Report

**Last updated:** 2026-12-16 04:18 IST

> ⚠️ **PAPER TRADING ONLY — No real money at risk**

## 💰 Portfolio Summary
| Metric | Value |
|---|---|
| Starting Capital | ₹100,000.00 |
| Current Value | ₹102,521.74 |
| Cash Available | ₹11,290.64 |
| Total P&L | 🟢 ₹+2,521.74 (+2.52%) |
| Drawdown from Peak | 🟢 -2.52% |

## 📂 Open Positions
| Stock | Qty | Entry | Stop | Target | Est. Value |
|---|---|---|---|---|---|
| AXISBANK | 11 | ₹1388.60 | ₹1428.81 | ₹1558.95 | ₹15,274.60 |
| HDFCBANK | 18 | ₹850.30 | ₹855.15 | ₹948.25 | ₹15,305.40 |
| ICICIBANK | 9 | ₹1661.00 | ₹1628.05 | ₹1851.57 | ₹14,949.00 |
| BAJFINANCE | 14 | ₹1060.50 | ₹1072.53 | ₹1205.58 | ₹14,847.00 |
| KOTAKBANK | 30 | ₹516.85 | ₹499.06 | ₹572.28 | ₹15,505.50 |
| SBIN | 14 | ₹1096.40 | ₹1050.12 | ₹1212.11 | ₹15,349.60 |

## 📋 Trade History (100 closed | Win rate 34% | Total P&L ₹+2,521.74)
| Time | Action | Stock | Qty | Price | P&L | Reason |
|---|---|---|---|---|---|---|
| 2026-12-16 04:18 | 🟢 BUY | SBIN | 14 | ₹1096.40 | — |  |
| 2026-12-16 04:18 | 🔴 SELL | SBIN | 13 | ₹1096.40 | ₹-396.50 | trailing_stop |
| 2026-12-16 03:56 | 🟢 BUY | KOTAKBANK | 30 | ₹516.85 | — |  |
| 2026-12-16 03:56 | 🔴 SELL | TCS | 5 | ₹2606.60 | ₹-302.50 | trailing_stop |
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

---
**Strategy:** Supertrend + RSI + MACD + ATR trailing stops + Support/Resistance

**Risk controls:** ATR stop loss | Trailing stops | 12% drawdown circuit breaker | 2% risk per trade

*Runs every 30 min on weekdays 9:15 AM – 3:30 PM IST via GitHub Actions*