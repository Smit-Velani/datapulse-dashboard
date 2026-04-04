# 📊 DataPulse Dashboard — Smit Velani's Master Analyzer
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![D3.js](https://img.shields.io/badge/D3.js-F9A03C?style=flat&logo=d3.js&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat&logo=jupyter&logoColor=white)

> A fully interactive, dark-themed data analytics dashboard that visualizes three real-world datasets live from CSV files — no backend, no framework, just pure HTML, CSS, D3.js and data.

---

## 🌐 Live Preview

> Open `index.html` with Live Server in VS Code → `http://127.0.0.1:5500`

---

## 📈 Key Numbers

| Dataset | Records | Key Metric |
|---------|---------|------------|
| 🛒 E-Commerce | 1,000 orders | $837,850 total revenue · 954 customers |
| 🌍 Climate | 7,300 readings | Avg CO₂: 417 ppm · Avg AQI: 99 · 10 stations |
| 📈 Stock Market | 3,600 records | 10 tickers · Avg daily return: 0.05% |
| **Total** | **11,900+ records** | **3 datasets · 52 columns** |

---

## ✨ Overview

**DataPulse Dashboard** is a personal data analytics project that brings together three independent datasets — E-Commerce, Climate, and Stock Market — into one unified, interactive dashboard. All data is read directly from CSV files using the Fetch API and rendered entirely on the client side using D3.js.

The project also includes three companion Jupyter notebooks for deep-dive Python analysis of each dataset.

---

## 🚀 Features

- 🛒 **E-Commerce Tab** — Revenue trends, category breakdown, city performance, top products, customer behavior
- 🌍 **Climate Tab** — Global temperature trends, CO₂ levels, AQI scores, seasonal patterns across 10 cities
- 📈 **Stock Market Tab** — Price trends, volatility, risk vs return, volume analysis for 10 major tickers
- 📊 **7 Interactive Chart Types** — Line, Area, Bar, Donut, Scatter (bubble), Heatmap, Horizontal Bar
- 🔢 **KPI Cards** — Key metrics summary for each dataset
- ⚡ **Performance Sparklines** — Live metric progress bars
- 🎨 **Dark Aesthetic UI** — Custom dark theme with cyan/red/green accents, grid background, glow effects
- 🖱️ **Hover Tooltips** — Contextual data on every chart element
- 📱 **Fully Responsive** — Adapts cleanly to any screen size
- 🔄 **LINE / AREA / BAR** toggle on the main trend chart

---

## 📁 Project Structure

```
datapulse-dashboard/
│
├── index.html                    ← Main dashboard entry point
│
├── data/
│   ├── ecommerce_orders.csv      ← 1,000 e-commerce orders (2023)
│   ├── climate_readings.csv      ← 7,300 climate readings (2022–2023)
│   └── stock_prices.csv          ← 3,600 daily stock records (2022–2023)
│
├── notebooks/
│   ├── 01_ecommerce_analysis.ipynb
│   ├── 02_climate_analysis.ipynb
│   └── 03_stock_analysis.ipynb
│
├── .gitignore
└── README.md
```

---

## 📦 Datasets

| Dataset | File | Rows | Columns | Description |
|---------|------|------|---------|-------------|
| 🛒 E-Commerce | `ecommerce_orders.csv` | 1,000 | 20 | Orders, revenue, customers, products, cities, channels |
| 🌍 Climate | `climate_readings.csv` | 7,300 | 17 | Temperature, CO₂, AQI, humidity from 10 global stations |
| 📈 Stocks | `stock_prices.csv` | 3,600 | 15 | Daily OHLCV, returns, volume for 10 major tickers |

### 🛒 E-Commerce Key Stats
| Metric | Value |
|--------|-------|
| Total Revenue | **$837,850** |
| Unique Customers | **954** |
| Repeat Customers | **520 (52%)** |
| Product Categories | **5** (Electronics, Clothing, Sports, Home, Other) |
| Cities Covered | **15** |
| Avg Review Score | **2.98 / 5** |

### 🌍 Climate Key Stats
| Metric | Value |
|--------|-------|
| Global Stations | **10** |
| Countries | **10** |
| Avg Temperature | **15.03°C** |
| Avg CO₂ Level | **417.11 ppm** |
| Avg AQI | **99.37** |
| Date Range | **2022 – 2023** |

### 📈 Stock Market Key Stats
| Metric | Value |
|--------|-------|
| Tickers | **AAPL · NVDA · MSFT · TSLA · GOOGL · AMZN · META · JNJ · JPM · XOM** |
| Sectors | **5** |
| Avg Daily Return | **0.05%** |
| Max Daily Gain | **+7.38%** |
| Max Daily Loss | **-6.30%** |
| Date Range | **2022 – 2023** |

---

## 📓 Jupyter Notebooks

Each notebook independently explores one dataset using Python.

### 01 — E-Commerce Analysis
- Monthly revenue trends
- Category and product performance
- Customer behavior (age, gender, repeat rate — **52% repeat customers**)
- Acquisition channel analysis
- Correlation heatmap
- Key KPIs: **$837,850 total revenue**, avg order value, review scores

### 02 — Climate & Environment Analysis
- Temperature trends by city and season
- CO₂ level tracking over time (**avg 417.11 ppm**)
- Air Quality Index (AQI) analysis (**avg AQI 99**)
- Seasonal pattern detection
- Scatter: Temperature vs AQI vs CO₂
- Key KPIs: global avg temp, avg CO₂ ppm, good air %

### 03 — Stock Market Analysis
- Normalized price trends across **10 major tickers**
- Daily returns and volatility (range: **-6.30% to +7.38%**)
- Risk vs Return bubble chart (annualized)
- Correlation matrix of stock returns
- Volume analysis by ticker
- Key KPIs: Sharpe ratio, best/worst performers, most volatile

---

## 🛠️ How to Run

### Dashboard (index.html)
1. Clone or download this repository
2. Open the project folder in **VS Code**
3. Install the **Live Server** extension if you haven't already
4. Right click `index.html` → **Open with Live Server**
5. Dashboard opens at `http://127.0.0.1:5500`

> ⚠️ You **must** use Live Server or any local web server. Opening `index.html` directly as `file://` will fail due to browser CORS restrictions on CSV fetching.

### Jupyter Notebooks
```bash
# Install dependencies
pip install pandas numpy matplotlib seaborn jupyter

# Launch Jupyter
jupyter notebook
```
Then open any notebook from the `notebooks/` folder.

---

## 🧰 Tech Stack

| Layer | Technology |
|-------|-----------|
| Structure | HTML5 |
| Styling | CSS3 (custom properties, grid, flexbox, animations) |
| Charts & Viz | **D3.js v7** — 7 chart types |
| Data Loading | Fetch API + custom CSV parser |
| Fonts | Google Fonts — Syne + Space Mono |
| Python Analysis | pandas, numpy, matplotlib, seaborn |
| Notebooks | Jupyter Notebook |
| Dev Server | VS Code Live Server |

---

## 👤 Author

**Smit Velani**
Data Science MS — Northeastern University

---

*Built with HTML · CSS · JavaScript · D3.js · Python · Jupyter*
