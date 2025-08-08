# Primetrade.ai-Internship
# Bitcoin Market Sentiment & Trader Performance Analysis

## 📌 Overview
This project analyzes the relationship between **Bitcoin market sentiment** (Fear/Greed Index) and **historical trader performance** from Hyperliquid.  
The goal is to uncover patterns that can guide **smarter trading strategies**.

## 📂 Datasets Used
1. **Bitcoin Market Sentiment Dataset**  
   - Columns: `Date`, `Classification` (Fear / Greed)  
   - Source: [Fear/Greed Data](https://drive.google.com/file/d/1PgQC0tO8XN-wqkNyghWc_-mnrYv_nhSf/view?usp=sharing)

2. **Historical Trader Data from Hyperliquid**  
   - Columns: `account`, `symbol`, `execution price`, `size`, `side`, `time`, `start position`, `event`, `closedPnL`, `leverage`, etc.  
   - Source: [Historical Trades Data](https://drive.google.com/file/d/1IAfLZwu6rJzyWKgBToqwSmmVYU6VbjVs/view?usp=sharing)

## 🛠️ Steps Performed
1. **Data Cleaning & Preparation**
   - Converted date/time formats to a consistent daily format.
   - Removed duplicates and handled missing values.
   - Filtered to focus on Bitcoin trades.
   - Converted numeric columns (PnL, leverage, size) to proper types.

2. **Data Aggregation**
   - Aggregated trader metrics daily:
     - Total trades
     - Unique traders
     - Total and average PnL
     - Win rate
     - Average leverage
   - Matched daily trader data with corresponding market sentiment.

3. **Exploratory Data Analysis (EDA)**
   - Compared performance metrics between Fear and Greed days.
   - Visualized trends over time.
   - Checked correlations between sentiment and trader outcomes.

4. **Pattern Discovery**
   - Identified periods where Fear or Greed led to higher/lower profitability.
   - Examined leverage behavior during different sentiment phases.
   - Studied how win rate shifts with sentiment.

5. **Insights & Strategy Suggestions**
   - Example findings:
     - Traders often use higher leverage during Greed periods, leading to larger losses.
     - Win rate tends to improve in early Fear phases.
     - Extreme Fear events sometimes precede price recoveries.

## 📊 Visualizations
- Line chart: PnL over time with sentiment coloring.
- Boxplots: Leverage distribution in Fear vs Greed days.
- Bar charts: Average PnL by sentiment type.

## 🎯 Key Insights
1. **Risk control during Greed** → Avoid over-leveraging during high optimism.
2. **Opportunities in Fear** → Consider scaling in cautiously during Fear phases.
3. **Sentiment shifts matter** → Sudden changes in sentiment often precede volatility.

## 🚀 Tools & Libraries
- **Python**
- pandas, numpy, matplotlib, seaborn
- Jupyter Notebook

## 📬 Author
- **Name:** [Your Name]  
- **Email:** [Your Email]  
- **GitHub:** [Your GitHub Link]  
- **LinkedIn:** [Your LinkedIn Link]
