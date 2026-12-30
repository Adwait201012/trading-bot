# 📈 Trading Bot — Live Portfolio Report

**Last updated:** 2026-12-30 14:42 IST

> ⚠️ **PAPER TRADING ONLY — No real money at risk**

## 💰 Portfolio Summary
| Metric | Value |
|---|---|
| Starting Capital | ₹100,000.00 |
| Current Value | ₹101,476.70 |
| Cash Available | ₹12,782.20 |
| Total P&L | 🟢 ₹+1,476.70 (+1.48%) |
| Drawdown from Peak | 🟢 -1.48% |

## 📂 Open Positions
| Stock | Qty | Entry | Stop | Target | Est. Value |
|---|---|---|---|---|---|
| AXISBANK | 10 | ₹1412.30 | ₹1363.24 | ₹1568.45 | ₹14,123.00 |
| ICICIBANK | 9 | ₹1624.40 | ₹1596.62 | ₹1784.00 | ₹14,619.60 |
| BAJFINANCE | 14 | ₹1067.70 | ₹1081.94 | ₹1207.84 | ₹14,947.80 |
| HDFCBANK | 18 | ₹850.75 | ₹825.23 | ₹930.91 | ₹15,313.50 |
| KOTAKBANK | 30 | ₹506.30 | ₹491.11 | ₹561.78 | ₹15,189.00 |
| TECHM | 16 | ₹906.35 | ₹879.16 | ₹1038.62 | ₹14,501.60 |

## 📋 Trade History (108 closed | Win rate 34% | Total P&L ₹+1,476.70)
| Time | Action | Stock | Qty | Price | P&L | Reason |
|---|---|---|---|---|---|---|
| 2026-12-30 11:16 | 🟢 BUY | TECHM | 16 | ₹906.35 | — |  |
| 2026-12-30 11:16 | 🟢 BUY | KOTAKBANK | 30 | ₹506.30 | — |  |
| 2026-12-30 11:16 | 🔴 SELL | TCS | 6 | ₹2432.40 | ₹-375.60 | trailing_stop |
| 2026-12-30 11:16 | 🔴 SELL | KOTAKBANK | 30 | ₹506.30 | ₹-316.50 | trailing_stop |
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

---
**Strategy:** Supertrend + RSI + MACD + ATR trailing stops + Support/Resistance

**Risk controls:** ATR stop loss | Trailing stops | 12% drawdown circuit breaker | 2% risk per trade

*Runs every 30 min on weekdays 9:15 AM – 3:30 PM IST via GitHub Actions*