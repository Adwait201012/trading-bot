# 📈 Trading Bot — Live Portfolio Report

**Last updated:** 2026-12-02 06:07 IST

> ⚠️ **PAPER TRADING ONLY — No real money at risk**

## 💰 Portfolio Summary
| Metric | Value |
|---|---|
| Starting Capital | ₹100,000.00 |
| Current Value | ₹103,172.84 |
| Cash Available | ₹11,253.04 |
| Total P&L | 🟢 ₹+3,172.84 (+3.17%) |
| Drawdown from Peak | 🟢 -3.17% |

## 📂 Open Positions
| Stock | Qty | Entry | Stop | Target | Est. Value |
|---|---|---|---|---|---|
| AXISBANK | 11 | ₹1388.60 | ₹1375.56 | ₹1558.95 | ₹15,274.60 |
| KOTAKBANK | 31 | ₹500.00 | ₹504.11 | ₹554.60 | ₹15,500.00 |
| INFY | 13 | ₹1151.30 | ₹1148.87 | ₹1331.71 | ₹14,966.90 |
| HCLTECH | 11 | ₹1424.10 | ₹1391.76 | ₹1629.60 | ₹15,665.10 |
| BAJFINANCE | 14 | ₹1085.50 | ₹1052.16 | ₹1229.04 | ₹15,197.00 |
| TCS | 6 | ₹2552.70 | ₹2464.28 | ₹2928.01 | ₹15,316.20 |

## 📋 Trade History (92 closed | Win rate 35% | Total P&L ₹+3,172.84)
| Time | Action | Stock | Qty | Price | P&L | Reason |
|---|---|---|---|---|---|---|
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
| 2026-11-27 13:08 | 🔴 SELL | BAJAJFINSV | 8 | ₹1849.00 | ₹-248.80 | trailing_stop |
| 2026-11-27 13:08 | 🔴 SELL | KOTAKBANK | 31 | ₹500.00 | ₹+354.95 | trailing_stop |
| 2026-11-27 13:08 | 🔴 SELL | SBIN | 14 | ₹1123.90 | ₹+877.80 | trailing_stop |
| 2026-11-26 18:37 | 🟢 BUY | TCS | 6 | ₹2517.30 | — |  |

---
**Strategy:** Supertrend + RSI + MACD + ATR trailing stops + Support/Resistance

**Risk controls:** ATR stop loss | Trailing stops | 12% drawdown circuit breaker | 2% risk per trade

*Runs every 30 min on weekdays 9:15 AM – 3:30 PM IST via GitHub Actions*