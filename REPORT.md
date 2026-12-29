# 📈 Trading Bot — Live Portfolio Report

**Last updated:** 2026-12-29 15:00 IST

> ⚠️ **PAPER TRADING ONLY — No real money at risk**

## 💰 Portfolio Summary
| Metric | Value |
|---|---|
| Starting Capital | ₹100,000.00 |
| Current Value | ₹102,168.80 |
| Cash Available | ₹12,689.40 |
| Total P&L | 🟢 ₹+2,168.80 (+2.17%) |
| Drawdown from Peak | 🟢 -2.17% |

## 📂 Open Positions
| Stock | Qty | Entry | Stop | Target | Est. Value |
|---|---|---|---|---|---|
| KOTAKBANK | 30 | ₹516.85 | ₹508.23 | ₹572.28 | ₹15,505.50 |
| TCS | 6 | ₹2495.00 | ₹2463.80 | ₹2870.19 | ₹14,970.00 |
| AXISBANK | 10 | ₹1412.30 | ₹1363.24 | ₹1568.45 | ₹14,123.00 |
| ICICIBANK | 9 | ₹1624.40 | ₹1596.62 | ₹1784.00 | ₹14,619.60 |
| BAJFINANCE | 14 | ₹1067.70 | ₹1057.59 | ₹1207.84 | ₹14,947.80 |
| HDFCBANK | 18 | ₹850.75 | ₹825.23 | ₹930.91 | ₹15,313.50 |

## 📋 Trade History (106 closed | Win rate 35% | Total P&L ₹+2,168.80)
| Time | Action | Stock | Qty | Price | P&L | Reason |
|---|---|---|---|---|---|---|
| 2026-12-29 11:41 | 🟢 BUY | HDFCBANK | 18 | ₹850.75 | — |  |
| 2026-12-29 11:41 | 🔴 SELL | HDFCBANK | 18 | ₹850.75 | ₹+8.10 | trailing_stop |
| 2026-12-22 10:48 | 🟢 BUY | BAJFINANCE | 14 | ₹1067.70 | — |  |
| 2026-12-22 10:48 | 🔴 SELL | BAJFINANCE | 14 | ₹1067.70 | ₹+100.80 | trailing_stop |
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

---
**Strategy:** Supertrend + RSI + MACD + ATR trailing stops + Support/Resistance

**Risk controls:** ATR stop loss | Trailing stops | 12% drawdown circuit breaker | 2% risk per trade

*Runs every 30 min on weekdays 9:15 AM – 3:30 PM IST via GitHub Actions*