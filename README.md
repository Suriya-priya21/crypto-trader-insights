# Crypto Trader Insights

This project explores the relationship between Bitcoin market sentiment and trader performance using two datasets: the **Fear & Greed Index** and **Hyperliquid historical trading data**. The goal is to uncover patterns in trading behavior and provide insights that can guide smarter crypto trading strategies.

## Datasets

1. **Fear & Greed Index**  
   - Columns: Date, Classification (Fear/Greed)  
   - Measures market sentiment on a daily basis.

2. **Historical Trader Data (Hyperliquid)**  
   - Columns: account, symbol, execution price, size, side, time, start position, event, closedPnL, leverage, etc.  
   - Contains detailed trading activity for multiple accounts.

## Methodology

1. **Data Loading & Preprocessing**  
   - Convert timestamps to datetime objects.  
   - Extract relevant columns and align data by date.  

2. **Exploratory Data Analysis (EDA)**  
   - Distribution plots for Fear vs Greed sentiment.  
   - Histograms and boxplots for Closed PnL and leverage.  

3. **Data Merging**  
   - Merge trader data with sentiment data on the `Date` column.  

4. **Analysis & Insights**  
   - Compute average Closed PnL and leverage by sentiment.  
   - Visualize PnL and leverage variations under Fear vs Greed.  
   - Perform statistical testing (t-test) to evaluate significance of PnL differences.

## Key Findings

- Trader performance (Closed PnL) and leverage usage vary with market sentiment.  
- Statistical tests indicate whether differences between Fear and Greed periods are significant.  
- Insights can inform risk management and trading strategy adjustments based on sentiment.

## Tools & Libraries

- Python 3  
- Pandas, NumPy  
- Matplotlib, Seaborn  
- SciPy (for statistical tests)

## Usage

1. Clone the repository:
   ```bash
   git clone <repo-url>
