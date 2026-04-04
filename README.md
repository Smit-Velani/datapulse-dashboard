📊 Smit Velani's Master Analyzer — DataPulse Dashboard
A fully interactive, dark-themed data analytics dashboard built with pure HTML, CSS, and D3.js. Visualizes three real-world datasets live from CSV files — no backend required.

🚀 Features

3 Dataset Tabs — E-Commerce, Climate, Stock Market
Live CSV Loading — reads directly from local CSV files via Fetch API
7 Chart Types — Line, Area, Bar, Donut, Scatter, Heatmap, Horizontal Bar
KPI Cards — key metrics per dataset
Performance Sparklines — live metric bars
Fully Responsive — adapts to any screen size
Dark Theme — custom design with D3.js animations and tooltips


📁 Project Structure
datapulse-dashboard/
├── index.html              ← Main dashboard (open this)
├── data/
│   ├── ecommerce_orders.csv
│   ├── climate_readings.csv
│   └── stock_prices.csv
├── notebooks/
│   ├── 01_ecommerce_analysis.ipynb
│   ├── 02_climate_analysis.ipynb
│   └── 03_stock_analysis.ipynb
├── .gitignore
└── README.md

📦 Datasets
FileRowsDescriptionecommerce_orders.csv1,000Orders, revenue, customers, products (2023)climate_readings.csv7,300Temperature, CO₂, AQI from 10 global stations (2022–2023)stock_prices.csv3,600Daily OHLCV for 10 major tickers (2022–2023)

🛠️ How to Run

Open the project folder in VS Code
Right click index.html → Open with Live Server
Dashboard loads at http://127.0.0.1:5500


⚠️ Must use Live Server — direct file open (file://) will block CSV fetching due to CORS.


🧰 Tech Stack

HTML5 / CSS3 / Vanilla JS
D3.js v7 — all charts and visualizations
Google Fonts — Syne + Space Mono
Python + Jupyter — for data exploration notebooks
pandas, numpy, matplotlib, seaborn — used in notebooks


📓 Notebooks
Each notebook independently explores one dataset with Python:

01_ecommerce_analysis.ipynb — Revenue trends, customer behavior, product performance
02_climate_analysis.ipynb — Temperature trends, CO₂ levels, seasonal patterns
03_stock_analysis.ipynb — Price trends, volatility, risk-return analysis


👨‍💻 Author
Smit Velani
DataPulse Dashboard — Personal Data Analytics Project