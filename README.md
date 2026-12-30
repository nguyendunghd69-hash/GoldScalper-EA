<h1 align="center">🥇 GoldScalper EA — Expert Advisor for MetaTrader 5</h1>

<p align="center">
  <strong>EMA Crossover · Higher-Timeframe Confirmation · Risk Management</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/MQL5--Expert%20Advisor-FF6D00?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/MetaTrader--5-0078D7?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/XAUUSD-B8860B?style=for-the-badge"/>
</p>

---

## 📖 Overview

A rule-based gold scalping robot for **MetaTrader 5** that combines trend confirmation, momentum and volatility filters with position sizing by risk.

### 🎯 What It Does

1. 📈 **Signals** on an EMA 35/89 crossover (M5 by default)
2. 🧭 **Confirms** trend with EMA 200 on H1
3. 🔍 **Filters** by RSI, ATR, spread and session
4. ⚖️ **Sizes** lots from a risk percentage
5. 🛡️ **Protects** with break-even and trailing stop

---

## 🏗️ System Architecture

```
Tick → New bar? → EMA crossover → HTF trend → RSI / ATR / Spread / Session
                                                        │
                                     Lot size → Order → Break-even / Trailing
```

---

## ✨ Key Features

### ⚡ Trading
| Feature | Description |
|---------|-------------|
| **Sessions** | London, New York or both |
| **Risk** | 1% per trade by default |
| **Stops** | SL 300 / TP 600 points by default |
| **Max positions** | 1 by default |
| **Tester ready** | Custom OnTester criterion |

---

## 🛠️ Tech Stack

| Component | Technology |
|-----------|-----------|
| **Language** | MQL5 |
| **Platform** | MetaTrader 5 |
| **Libraries** | Standard Trade library |

---

## 📂 Project Structure

```
GoldBot.mq5    # Expert Advisor
```

---

## ⚠️ Disclaimer

> This is a **showcase repository**. Source code is not included.  
> Trading involves risk of loss. No performance is claimed or guaranteed.

---

## 📄 License

All rights reserved.

---

<p align="center">
  <strong>Nguyễn Mạnh Dũng</strong>
  <br/>
  <a href="https://github.com/nguyendunghd69-hash">github.com/nguyendunghd69-hash</a>
</p>
