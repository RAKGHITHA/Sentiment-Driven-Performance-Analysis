# Sentiment vs Trader Performance Analysis

## Objective

This project analyzes how trader performance and behavior change across different market sentiment regimes (Fear, Greed, Neutral).

### Goals
- Determine whether profitability differs by sentiment  
- Identify behavioral shifts across regimes  
- Detect regime-based trader specialization  

---

## Datasets

### 1. Fear & Greed Index
- Date range: Feb 2018 – May 2025  
- Columns:
  - `date`
  - `classification`
  - `sentiment`

Extreme categories were consolidated:
- Extreme Fear → Fear  
- Extreme Greed → Greed  

Final sentiment categories:
- Fear  
- Greed  
- Neutral  

---

### 2. Historical Trade Data
- Date range: May 2023 – May 2025  
- ~211,000 trades  
- Key columns:
  - `Account`
  - `Size USD`
  - `Side` (BUY/SELL)
  - `Closed PnL`
  - `Timestamp`

---

## Data Preparation

1. Converted timestamps to datetime  
2. Created daily `date` column  
3. Merged trades with sentiment data on `date`  
4. Removed duplicates  
5. Created:
   - `win` flag (`Closed PnL > 0`)  
   - Daily account-level PnL aggregation  

Final merged dataset: **211,218 rows**

---

## Methodology

Analysis was performed at the **daily account level** to remove trade-level noise.

### Metrics Calculated
- Average Daily PnL  
- Daily Win Rate  
- Volatility (Standard Deviation)  
- Sharpe-like Ratio (`Mean / Std Dev`)  
- Average Position Size  
- Regime dominance per trader  

---

## Results

### Average Daily PnL
- Fear: **5185**  
- Greed: **4144**  
- Neutral: **3438**  

Highest raw profit occurs during Fear.

---

### Daily Win Rate
- Fear: **60.4%**  
- Greed: **64.3%**  
- Neutral: **62.2%**  

Highest win frequency occurs during Greed.

---

### Volatility (Risk)
- Fear: **31,224**  
- Greed: **29,252**  
- Neutral: **17,447**  

Fear has the highest volatility.

---

### Risk-Adjusted Performance (Sharpe-like)
- Fear: **0.166**  
- Greed: **0.142**  
- Neutral: **0.197**  

Neutral delivers the strongest risk-adjusted performance.

---

## Behavioral Insights

### Regime Specialization

Performance correlation across regimes:
- Fear vs Greed: **0.12**  
- Fear vs Neutral: **0.40**  
- Greed vs Neutral: **0.25**

Low correlation suggests different traders outperform in different sentiment environments.

---

### Position Sizing Behavior

Average size per regime:
- Fear: **6177**  
- Greed: **5846**  
- Neutral: **7381**

Traders increase position size most during Neutral conditions despite lower raw profitability.

---

## Conclusion

Market sentiment materially impacts:
- Trader profitability  
- Risk profile  
- Position sizing  
- Trader specialization  

Three distinct regimes emerge:

- **Fear** → High return, high volatility  
- **Greed** → Highest win rate  
- **Neutral** → Best risk-adjusted performance  

Performance consistency across regimes is low, indicating regime-dependent skill specialization.

---

## Future Work

- Cluster traders by dominant regime  
- Analyze drawdowns by sentiment  
- Build regime-based allocation strategy  
- Test sentiment rotation strategies  