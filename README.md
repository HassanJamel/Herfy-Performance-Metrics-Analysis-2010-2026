<p align="center">
  <a href="https://www.kaggle.com/code/hassanjameelahmed/herfy-performance-metrics-analysis-2010-2026" target="_blank">
    <img src="Herfy Operational Financial Analytics.jpg" alt="Herfy" alt="Herfy" width="600">
  </a>
</p>
<br>

# Herfy Food Services Company - Historical Stock Data Analysis

## SEO-Optimized Project Name and Description
**Project Name:** Herfy Food Services (Tadawul: 6002) - Historical Stock Market Dataset (2010-2026)
**Description:** A comprehensive dataset containing the historical daily stock prices and trading volumes of Herfy Food Services Company, one of Saudi Arabia's premier fast-food chains and food services providers. This dataset includes Open, High, Low, Close prices, and Volume data, ideal for time series forecasting, algorithmic trading strategy development, and financial market analysis of the Saudi Exchange (Tadawul).

## Top 5 Kaggle Tags
1. `Finance`
2. `Time Series Analysis`
3. `Stock Market`
4. `Saudi Arabia`
5. `Predictive Modeling`

## Dataset Coverage
This dataset comprehensively covers the daily trading metrics of Herfy Food Services Company stock over a nearly 16-year period. It provides critical indicators of market sentiment, stock volatility, and trading liquidity on the Saudi Exchange (Tadawul) under the ticker symbol 6002. It serves as a strong foundation for conducting detailed exploratory data analysis (EDA) and financial forecasting.

## Temporal and Geospatial Scope
- **Start Date:** 03/03/2010
- **End Date:** 01/29/2026
- **Geospatial Scope:** Riyadh, Saudi Arabia (Saudi Exchange - Tadawul)

## Column Details and Specifications
The dataset comprises the following 6 columns:
- **Date**: The trading day on which the transaction occurred (Format: MM/DD/YYYY).
- **Open**: The initial price of the stock at the opening of the trading session (in SAR).
- **High**: The highest price reached by the stock during the trading session (in SAR).
- **Low**: The lowest price reached by the stock during the trading session (in SAR).
- **Close**: The final price of the stock at the end of the trading session, adjusted for splits and dividends (in SAR).
- **Volume**: The total number of shares traded during the session.

## Data Provenance
- **Source:** The data originates from the Saudi Exchange (Tadawul), the sole entity authorized to act as a securities exchange in Saudi Arabia. 
- **Transformations:** Raw trading data was extracted and aggregated on a daily basis. Missing values for non-trading days (weekends and public holidays) were naturally omitted. The prices have been cleaned and validated for consistency, ensuring any corporate actions (like stock splits or dividends) are reflected appropriately in the Close prices.

## Dataset Collection Methodology
The data was collected programmatically via financial data APIs and directly cross-referenced with Tadawul's historical data archives. The extraction pipeline queried the daily historical stock prices of Herfy Food Services Company (Ticker: 6002). Following the extraction, data formatting procedures were applied to standardize the date formats to MM/DD/YYYY and ensure numerical continuity in the pricing columns. Data integrity checks were performed to align trading volumes with market reports.

## Biggest Problems and Challenges
1. **Market Volatility and External Shocks:** The dataset spans across multiple global and regional economic events (e.g., oil price fluctuations, global pandemics, changes in consumer spending patterns). Accounting for these external, non-linear shocks in predictive models is challenging.
2. **Data Gaps (Weekends & Holidays):** Financial data naturally excludes weekends and Saudi national holidays (like Eid al-Fitr and Eid al-Adha). Handling these irregular time gaps requires careful imputation or specialized time-series techniques.
3. **Dividend and Split Adjustments:** Ensuring that historical prices accurately reflect stock splits and dividends is a continuous challenge. Failing to account for corporate actions can lead to inaccurate backtesting of trading algorithms.
4. **Volume Spikes:** Occasional, extreme spikes in trading volume due to institutional block trades or major earnings announcements can act as outliers, skewing model training.

## Source of Dataset
- **Primary Source:** Saudi Exchange (Tadawul) and historical financial data repositories.
- **Link to Source:** [Saudi Exchange - Herfy Food Services (6002)](https://www.saudiexchange.sa/wps/portal/tadawul/home/)

## Step-by-Step Problem Development
1. **Contextualizing the Problem:** The food services and consumer discretionary sector in Saudi Arabia is highly competitive and sensitive to macroeconomic variables (like inflation, VAT changes, and consumer purchasing power). Investors need robust tools to analyze how these companies perform over long periods.
2. **Identifying the Data Need:** To forecast future price movements or analyze past volatility, analysts require clean, reliable, and continuous historical stock data. Herfy Food Services, as a major player, provides an excellent proxy for analyzing the sector's overall health.
3. **Data Acquisition:** The historical pricing data (Open, High, Low, Close, Volume) was systematically downloaded and consolidated from financial portals, targeting the Tadawul ticker 6002.
4. **Data Cleaning and Formatting:** The raw data underwent preprocessing. Dates were standardized, duplicate rows were removed, and pricing structures were verified to ensure accurate chronological progression.
5. **Structuring for Machine Learning (The Kaggle Phase):** The structured dataset was then formatted into a clean CSV file. By adding rich metadata, establishing a clear temporal scope (2010–2026), and defining the columns, the dataset is now primed for the Kaggle community to build predictive models, run moving average strategies, and perform sentiment impact analysis.
