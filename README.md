
## 📁 Project Structure

```text
german-stock-market-analytics/
│
├── data/
│   ├── raw/                         # Original datasets
│   ├── processed/                   # Cleaned and transformed datasets
│   └── README.md                    # Data sources and documentation
│
├── notebooks/
│   ├── 01_data_collection.ipynb     # Collect stock market data
│   ├── 02_data_cleaning.ipynb       # Clean and preprocess data
│   ├── 03_exploratory_analysis.ipynb # Exploratory data analysis
│   ├── 04_stock_performance.ipynb   # Stock performance analysis
│   ├── 05_risk_analysis.ipynb       # Financial risk analysis
│   └── 06_portfolio_analysis.ipynb  # Portfolio performance analysis
│
├── sql/
│   ├── schema.sql                   # Database schema
│   ├── data_import.sql              # Import stock market data
│   ├── stock_performance.sql        # Stock performance queries
│   ├── sector_analysis.sql          # Sector-wise analysis
│   ├── risk_analysis.sql            # Risk calculation queries
│   └── portfolio_analysis.sql       # Portfolio analysis queries
│
├── powerbi/
│   ├── stock_market_dashboard.pbix  # Interactive Power BI dashboard
│   └── screenshots/                 # Dashboard screenshots
│
├── reports/
│   ├── executive_summary.md         # Executive summary
│   └── business_insights.md         # Key findings and insights
│
├── src/
│   ├── data_collection.py           # Data collection scripts
│   ├── data_cleaning.py             # Data cleaning functions
│   └── calculations.py              # Financial calculations
│
├── requirements.txt                 # Python dependencies
├── .gitignore                       # Git ignored files
└── README.md                        # Project documentation
```
