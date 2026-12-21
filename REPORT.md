# 📈 Trading Bot — Live Portfolio Report

**Last updated:** 2026-12-21 11:53 IST

> ⚠️ **PAPER TRADING ONLY — No real money at risk**

## 💰 Portfolio Summary
| Metric | Value |
|---|---|
| Starting Capital | ₹100,000.00 |
| Current Value | ₹102,059.90 |
| Cash Available | ₹12,689.40 |
| Total P&L | 🟢 ₹+2,059.90 (+2.06%) |
| Drawdown from Peak | 🟢 -2.06% |

## 📂 Open Positions
| Stock | Qty | Entry | Stop | Target | Est. Value |
|---|---|---|---|---|---|
| HDFCBANK | 18 | ₹850.30 | ₹855.15 | ₹948.25 | ₹15,305.40 |
| BAJFINANCE | 14 | ₹1060.50 | ₹1072.53 | ₹1205.58 | ₹14,847.00 |
| KOTAKBANK | 30 | ₹516.85 | ₹508.23 | ₹572.28 | ₹15,505.50 |
| TCS | 6 | ₹2495.00 | ₹2463.80 | ₹2870.19 | ₹14,970.00 |
| AXISBANK | 10 | ₹1412.30 | ₹1363.24 | ₹1568.45 | ₹14,123.00 |
| ICICIBANK | 9 | ₹1624.40 | ₹1575.67 | ₹1784.00 | ₹14,619.60 |

## 📋 Trade History (104 closed | Win rate 34% | Total P&L ₹+2,059.90)
| Time | Action | Stock | Qty | Price | P&L | Reason |
|---|---|---|---|---|---|---|
| 2026-12-21 11:13 | 🟢 BUY | ICICIBANK | 9 | ₹1624.40 | — |  |
| 2026-12-21 11:13 | 🔴 SELL | ICICIBANK | 9 | ₹1624.40 | ₹-329.40 | trailing_stop |
| 2026-12-18 10:03 | 🟢 BUY | AXISBANK | 10 | ₹1412.30 | — |  |
| 2026-12-18 10:03 | 🔴 SELL | AXISBANK | 11 | ₹1412.30 | ₹+260.70 | trailing_stop |
| 2026-12-17 10:34 | 🟢 BUY | TCS | 6 | ₹2495.00 | — |  |
| 2026-12-17 10:34 | 🔴 SELL | WIPRO | 82 | ₹187.70 | ₹-79.54 | trailing_stop |
| 2026-12-16 15:26 | 🟢 BUY | WIPRO | 82 | ₹188.67 | — |  |
| 2026-12-16 15:26 | 🔴 SELL | SBIN | 14 | ₹1074.00 | ₹-313.60 | signal |
| 2026-12-16 04:18 | 🟢 BUY | SBIN | 14 | ₹1096.40 | — |  |
| 2026-12-16 04:18 | 🔴 SELL | SBIN | 13 | ₹1096.40 | ₹-396.50 | trailing_stop |
| 2026-12-16 03:56 | 🟢 BUY | KOTAKBANK | 30 | ₹516.85 | — |  |
| 2026-12-16 03:56 | 🔴 SELL | TCS | 5 | ₹2606.60 | ₹-302.50 | trailing_stop |
| 2026-12-08 14:55 | 🟢 BUY | TCS | 5 | ₹2667.10 | — |  |
| 2026-12-08 14:55 | 🔴 SELL | KOTAKBANK | 31 | ₹518.80 | ₹+582.80 | trailing_stop |
| 2026-12-07 20:13 | 🟢 BUY | BAJFINANCE | 14 | ₹1060.50 | — |  |

---
**Strategy:** Supertrend + RSI + MACD + ATR trailing stops + Support/Resistance

**Risk controls:** ATR stop loss | Trailing stops | 12% drawdown circuit breaker | 2% risk per trade

*Runs every 30 min on weekdays 9:15 AM – 3:30 PM IST via GitHub Actions*