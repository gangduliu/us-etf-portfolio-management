# 📊 US Stock & ETF Portfolio Management Dashboard

* **Live Demo**: [US Stock Portfolio Management Dashboard](https://us-etf-portfolio-management-mxqpyxamxnvnsptw2kuazu.streamlit.app/)
* **Introducation**: [US Stock Portfolio Management Dashboard](https://buymeacoffee.com/qingning618/us-stock-portfolio-management-dashboard)

---

### 🌟 Introduction
This is a professional-grade **US Stock & ETF Portfolio Management Dashboard** built with **Python** and **Streamlit**. Designed specifically for long-term index investors, dollar-cost averaging (DCA) practitioners, and quantitative asset allocators, it offers a comprehensive suite of analytical tools. Features include asset-style differentiated health checks, one-click rebalancing calculators, and passive income/dividend forecasts.

---

### ✨ Core Features
- 💼 **Portfolio Management & Rebalancing (`Portfolio & Rebalance`)**
  - Interactive editing for holdings, cost bases, and target weights, featuring **lossless JSON/CSV backup & restore**.
  - **DCA Rebalancing Calculator**: Supports joint calculation for existing holdings adjustments and new capital injections, generating precise execution orders.
  - **Passive Income Forecast**: Calculates portfolio weighted dividend yield and projects a **12-month dividend calendar**.
- 🛡️ **Style-Differentiated Portfolio Health Check (`Health Advisory`)**
  - Automatically identifies asset classes and applies tailored risk management thresholds: **Broad Market ETFs**, **Sector/Theme ETFs**, and **Individual Stocks**, providing early warnings for over-concentration.

---

### 📂 Directory Structure
```text
.
├── app.py                      # Root router & global sidebar
├── pages/                      # Streamlit page directory
│   └── 1_portfolio.py        # Holdings management, health advisory, rebalancing & dividend projections
├── strategy.py                 # Core quantitative algorithms & risk management logic
├── ui.py                       # UI rendering components (CSS styles, KPI cards, banners)
├── data.py                     # Data fetcher, caching & robust 3-tier dividend yield engine (yfinance)
├── requirements.txt            # Python dependency list
└── README.md                   # Project documentation
```

---

### 🍋‍🟩 Support My Work

If you find my projects or tools helpful, feel free to buy me a coffee! Your support helps keep my open-source tools running and motivates me to build more.

[![Buy me a lime](https://img.buymeacoffee.com/button-api/?text=Buy%20me%20a%20lime&emoji=🍋‍🟩&slug=qingning618&button_colour=40DCA5&font_colour=ffffff&font_family=Cookie&outline_colour=000000&coffee_colour=FFDD00)](https://buymeacoffee.com/qingning618)