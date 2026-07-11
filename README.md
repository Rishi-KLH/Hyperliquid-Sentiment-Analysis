# Hyperliquid Trader Behavior Analysis Using Bitcoin Market Sentiment

## Project Overview

This project analyzes how Bitcoin market sentiment (Fear & Greed Index) is related to trader behavior on Hyperliquid. The analysis combines daily market sentiment with historical trading data to understand how trader performance changes under different market conditions.

## Objective

The main objectives of this project are to:

- Clean and prepare the datasets.
- Merge the two datasets using the trade date.
- Analyze trader behavior under different market sentiments.
- Compare profitability, win rate, trading activity, and position size.
- Provide insights based on the analysis.

## Dataset

The project uses two datasets:

### 1. Bitcoin Fear & Greed Index
- Daily sentiment score
- Market sentiment category

### 2. Hyperliquid Historical Trader Data
- Account
- Execution Price
- Position Size
- Closed PnL
- Trading Direction
- Timestamp
- Trade Details


## Project Steps

1. Load both datasets.
2. Check for missing values and duplicate records.
3. Convert timestamp columns to datetime.
4. Merge the datasets using the trade date.
5. Perform exploratory data analysis.
6. Create visualizations.
7. Perform statistical testing (ANOVA).
8. Segment traders based on trading behavior.
9. Summarize the findings and recommendations.


## Tools Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Jupyter Notebook


## Key Findings

- Extreme Greed showed the highest average Closed PnL and win rate.
- Fear periods had the highest trading activity and the largest average position size.
- The ANOVA test indicated that average Closed PnL differed across market sentiment categories.
- Trader behavior changed under different market sentiment conditions.


## Folder Structure

Hyperliquid-Sentiment-Analysis/
│
|--- data/
├── notebooks/
│   └── analysis.ipynb
├── outputs/
│   └── charts/
├── README.md
├── requirements.txt
└── .gitignore


## How to Run

1. Clone this repository.

git clone <repository-url>

2. Install the required packages.

pip install -r requirements.txt

3. Open the notebook.

jupyter notebook

4. Run all the cells in `analysis.ipynb`.

## Future Work

- Include additional market indicators.
- Build a machine learning model for prediction.
- Create an interactive dashboard.
- Analyze more trading metrics.