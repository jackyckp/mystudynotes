# APS1051: Portfolio Management under Real Market Constraints
## Session 7 Study Notes (English)

**Course:** APS1051: Portfolio Management under Real Market Constraints  
**Session Theme:** **The Analytical Foundations of Active Portfolio Management: Macroeconomic Fundamental Analysis, The Federal Reserve Policy Architecture, 16 Core Technical Indicators, and Intermarket Dynamics** — bridging macroeconomic economic reports with market microstructure, decoding the 4-quadrant Fed Monetary-Fiscal Policy Mix, mastering the 16 quantitative technical indicators (from Hull MA and Bollinger Squeeze to Ichimoku Clouds), and diagnosing intermarket regime shifts across Bonds, Equities, Commodities, and Currencies.

---

### Source Materials Synthesized
* `S7A`: `S7 A SESSION 7 README FIRST UPDT2(ASSIGNMENT QUESTIONS).docx`
* `S7A`: `S7 PPP 1 FUNDAMENTAL ANALYSIS.pptx` & `S7 COMMENTS ON PPP 1 FUND ANALYSIS.pdf`
* `S7A`: `S7 PPP 2 TECHNICAL ANALYSIS.pptx` & `S7 COMMENTS ON PPP 2 TECH ANALYSIS..pdf`
* `S7D`: `SESSION 7 README FIRST (HWK QUESTIONS).docx`
* `S7D`: `THE FED ABOVE TECH & FUND ANALYSIS`: `FedFiscalPolicyMix(Corr).pptx`, `FiscalFiscalPolicyMix.pdf` (Brimmer & Sinai AER), `LIQUIDITY.xlsx`
* `S7E Bonus`: `IntermarketAnalysis.pptx`, `CONTRACT MANAGEMENT FOR TRADERS.ppt`, `KellyCriterion_UPLOAD` (`Fortunes Formula`, `DownloadFromYahoo.ipynb`, `ImpliedVolatility_Example.py`)

> **Notation Standard:** In strict accordance with the quantitative standard of this workspace, all mathematical expressions are rendered in clean, unambiguous plain-text notation (no raw LaTeX dollar formatting), ensuring seamless readability and export stability.

---

## 0. Executive Big Picture: The Macro-Technical-Execution Pipeline

A classic tension in quantitative finance exists between two schools of thought:
1. **Fundamental Analysis:** Studies macroeconomic forces, fiscal/monetary policies, and supply/demand dynamics that dictate intrinsic value and secular direction.
2. **Technical Analysis:** Analyzes price action, volume, and volatility manifolds to determine exact timing, entry/exit thresholds, and market sentiment.

In Session 7, these disciplines are synthesized into a unified multi-asset trading and risk management pipeline:

```mermaid
flowchart TD
    subgraph MacroCore["1. Macro & Sovereign Level (The Sovereign Anchor)"]
        Fed["Federal Reserve & Treasury Policy Mix<br>(Money Supply vs. Collateral Supply)"]
        Liquidity["US Net Liquidity Formula:<br>Fed Assets - (TGA + RRP)"]
        MacroReports["20 Core Economic Reports<br>(CPI, NFP, ISM, Housing, GDP)"]
        Fed & Liquidity & MacroReports --> MacroMatrix["Macro Directional Reaction Matrix:<br>Aggregate Bias on Bonds, Equities, USD, Gold"]
    end

    subgraph IntermarketCore["2. Intermarket Cross-Asset Flow (John Murphy Framework)"]
        MacroMatrix --> Intermarket["Intermarket Asset Class Rotation:<br>Bond Peak -> Stock Peak -> Commodity Peak"]
        Intermarket --> Regimes["Macro Regimes (T5YIE Break-Even):<br>Inflation vs. Deflation Worries & Yen Carry Trade"]
    end

    subgraph TechnicalCore["3. Technical Tactical Execution (16 Indicators)"]
        Regimes --> Trend["Trend & Filter Engine:<br>Hull MA, GMMA, Heikin-Ashi, Ichimoku Cloud"]
        Regimes --> Vol["Volatility & Mean Reversion:<br>Bollinger/Keltner TTM Squeeze, Reg Channel, PSAR"]
        Regimes --> Mom["Momentum & Oscillators:<br>MACD, RSI, Stochastics, CCI"]
    end

    subgraph RiskMgmt["4. Position Sizing & Execution"]
        Trend & Vol & Mom --> Execution["Options Trading (ThinkorSwim) & Sector ETF Sizing"]
        Execution --> Kelly["Contract & Risk Sizing:<br>Kelly Criterion & Capital Protection"]
    end
```

### Why Must a Quantitative Portfolio Manager Master Both?
1. **The Self-Fulfilling Prophecy Dynamic (Aronson's Evidence-Based Technical Analysis):** Even indicators lacking formal axiomatic economic foundations become self-fulfilling market drivers because millions of institutional algorithms, market makers, and floor traders execute orders based on identical chart levels (e.g. 200 SMA, Bollinger BandWidth squeezes, Pivot Points).
2. **Options and Volatility Feedstock:** Tactical quantitative execution (such as deploying credit spreads, iron condors, or directional options on ThinkorSwim) requires a directional bias from macroeconomic fundamentals combined with precise volatility timing from technical bands.
3. **Regime Conditioning:** Technical breakout signals fail completely during macroeconomic transitions if the manager ignores the Federal Reserve's monetary-fiscal stance or the intermarket liquidity regime.

---

## 1. Fundamental Analysis: The 20 Core Macroeconomic Reports

Fundamental analysis evaluates the underlying economic forces of supply, demand, employment, and monetary velocity. In this course, the curriculum isolates the **20 most influential economic reports** released by sovereign agencies and private survey bodies in the United States.

```
+----------------------------------------------------------------------------------------------------+
|                               THE 20 CORE MACROECONOMIC REPORTS COMPENDIUM                         |
+----------------------------------------------------------------------------------------------------+
| Report Name                | Source & Frequency | Survey Mechanism & Economic Scope                |
+----------------------------+--------------------+--------------------------------------------------+
| 1. Beige Book              | Federal Reserve    | Qualitative summary across 12 Fed districts;    |
|                            | 8x per year        | directly informs upcoming FOMC rate decisions.   |
| 2. Chicago PMI             | MNI Indicators     | Survey of 200+ purchasing managers in Chicago;   |
|                            | Monthly            | national manufacturing proxy; 50 is threshold.   |
| 3. Consumer Confidence     | Conference Board   | Survey of 5,000 households on current/future     |
|                            | Monthly            | conditions; changes > 5 points are significant.  |
| 4. Consumer Price Index    | BLS                | Basket of retail goods/services; Core CPI        |
|    (CPI & Core CPI)        | Monthly            | excludes food/energy; primary inflation anchor.  |
| 5. Durable Goods Orders    | Census Bureau      | Orders of items with lifespan > 3 years; direct   |
|                            | Monthly            | gauge of business capex and long-term demand.    |
| 6. Employment Cost Index   | BLS                | Measures change in total employee compensation;  |
|    (ECI)                   | Quarterly          | wage-push inflation indicator; bond market risk. |
| 7. Employment Situation    | BLS                | Non-Farm Payrolls (NFP) + Household Unemployment |
|    (NFP & Jobless Rate)    | Monthly (1st Fri)  | Rate; the premier market-moving growth release.  |
| 8. Existing Home Sales     | NAR                | Completed transactions of existing homes; forms  |
|                            | Monthly            | ~84% of total real estate market activity.       |
| 9. Gross Domestic Product  | BEA                | Total market value of all final goods/services;  |
|    (GDP)                   | Quarterly (3 est.) | healthy non-inflationary growth target: 2-2.5%.  |
| 10. Housing Starts &       | Census Bureau      | Number of new residential homes under construction|
|     Building Permits       | Monthly            | and authorized; leading indicator (4% of GDP).   |
| 11. Industrial Production  | Federal Reserve    | Physical output of factories, mines, utilities;   |
|     & Capacity Utilization | Monthly            | Capacity > 85% signals bottleneck inflation.     |
| 12. Initial Jobless Claims | Dept. of Labor     | First-time unemployment filings; 4-week MA       |
|                            | Weekly (Thursday)  | used to filter noise; moves > 30k are critical.  |
| 13. ISM Manufacturing      | Inst. Supply Mgmt. | Survey of 300+ procurement executives; new orders|
|                            | Monthly (1st day)  | production, prices; > 50 expansion, < 50 decline.|
| 14. ISM Services           | Inst. Supply Mgmt. | Survey of 370+ service executives; covers 75%+   |
|                            | Monthly (3rd day)  | of US economy (finance, tech, healthcare, etc.). |
| 15. New Home Sales         | Census Bureau      | Signed purchase contracts for newly built homes; |
|                            | Monthly            | highly sensitive to current mortgage rates.      |
| 16. Personal Income &      | BEA                | Income and spending; Americans spend ~95 cents   |
|     Consumption (PCE)      | Monthly            | of each dollar; PCE drives 2/3 of US GDP.        |
| 17. Philadelphia Fed       | Philly Fed         | Manufacturing survey in PA, NJ, and DE; highly   |
|     Business Outlook       | Monthly (3rd Thu)  | correlated with and predictive of national ISM.  |
| 18. Producer Price Index   | BLS                | Wholesale factory-gate price changes; leading    |
|     (PPI & Core PPI)       | Monthly            | pipeline indicator for subsequent consumer CPI.  |
| 19. Retail Sales           | Census Bureau      | Total sales at retail establishments; core       |
|     (Headline & Ex-Autos)  | Monthly            | series excludes autos/gas to isolate real demand.|
| 20. International Trade    | BEA / Census       | Export minus import balance of goods & services; |
|     Balance                | Monthly            | represents 12-14% of GDP; impacts USD and alpha. |
+----------------------------------------------------------------------------------------------------+
```

---

## 2. The Macroeconomic Cross-Asset Directional Reaction Matrix

Rather than analyzing economic reports in isolation, institutional macro desks synthesize simultaneous releases into a **Cross-Asset Directional Reaction Matrix**. This matrix maps whether an economic surprise ("Up" relative to expectations or prior prints) exerts upward (+1) or downward (-1) pressure across four core financial assets:
1. **US Government Bonds (Treasury Prices)**
2. **US Equities (S&P 500 / Dow Jones)**
3. **US Dollar Index (DXY)**
4. **Gold (Commodity & Monetary Metal)**

```
+----------------------------------------------------------------------------------------------------+
|                         THE MACROECONOMIC ASSET REACTION MATRIX                                    |
+-----------------------------------+---------------+---------------+---------------+----------------+
| Economic Report (Surprise "UP")   | US Bonds (P)  | US Stocks (S) | US Dollar (D) | Gold Price (G) |
+-----------------------------------+---------------+---------------+---------------+----------------+
| 1. Interest Rates (Fed Hike)      |     DOWN      |     DOWN      |      UP       |     DOWN       |
| 2. Gross Domestic Product (GDP)   |     DOWN      |      UP       |      UP       |     DOWN       |
| 3. Auto / Retail Sales            |     DOWN      |      UP       |      UP       |     DOWN       |
| 4. ISM / NAPM Manufacturing Index |     DOWN      |      UP       |      UP       |     DOWN       |
| 5. Payroll Employment (NFP)       |     DOWN      |      UP       |      UP       |     DOWN       |
| 6. Unemployment Rate (Increases)  |      UP       |     DOWN      |     DOWN      |      UP        |
| 7. Consumer Price Index (CPI)     |     DOWN      |     DOWN      |      UP       |   UP / DOWN*   |
| 8. Producer Price Index (PPI)     |     DOWN      |     DOWN      |      UP       |     DOWN       |
| 9. Durable Goods Orders           |     DOWN      |      UP       |      UP       |     DOWN       |
| 10. Housing Starts & Permits      |     DOWN      |      UP       |      UP       |     DOWN       |
| 11. Industrial Production         |     DOWN      |      UP       |      UP       |     DOWN       |
| 12. Capacity Utilization (>85%)   |     DOWN      |     DOWN      |      UP       |     DOWN       |
| 13. Initial Jobless Claims (Up)   |      UP       |     DOWN      |     DOWN      |      UP        |
| 14. Consumer Confidence           |     DOWN      |      UP       |      UP       |     DOWN       |
| 15. Personal Income & Consumption |     DOWN      |      UP       |      UP       |     DOWN       |
| 16. Trade Deficit (Expands)       |      UP       |     DOWN      |     DOWN      |      UP        |
+-----------------------------------+---------------+---------------+---------------+----------------+
*Note: Gold behaves as an inflation hedge long-term, but reacts negatively short-term to hot CPI due to soaring real yields.
```

### The Scoring Algorithm: Directional Sentiment Quantification
Assuming an equal-weighted heuristic where all reports carry unit weight:
1. When a report prints higher than consensus, assign direction based on the matrix (+1 for positive price pressure, -1 for negative).
2. For an asset $A$ (e.g., Gold), sum the directional scores across all $N=20$ reports:
   $$\text{Macro Score}(A) = \sum_{i=1}^{N} s_i, \quad s_i \in \{-1, +1\}$$
3. Normalize to compute the aggregate percentage macroeconomic bias:
   $$\text{Macro Bias \%}(A) = \frac{\text{Macro Score}(A) + N}{2N} \times 100\%$$
   *Example:* If Gold receives 15 positive responses out of 20, the calculated upward directional probability is:
   $$\text{Bias} = \frac{15}{20} = 75\%$$

### Advanced Engineering Extensions: Moving Beyond Equal Weights
In professional quant implementations, the equal-weight assumption is replaced by:
1. **Dynamic Volatility Weighting ($w_i$):** Weighting each report by its historical standardized surprise normalized by the asset's realized intraday variance.
2. **Principal Component Analysis (PCA):** Extracting the first two latent orthogonal factors (Growth Factor vs. Inflation Factor) from the 20-series covariance matrix.
3. **Bayesian Regime Updating:** Adjusting prior asset allocation weights dynamically as new reports hit the tape, updating posterior probability distributions for recession versus expansion.

---

## 3. Technical Analysis: The 16 Core Quantitative Indicators

Technical analysis is the visual and mathematical study of asset price action and volume manifolds. It operates under the foundational premise that prices do not follow a pure random walk, but exhibit systematic, non-stationary patterns driven by institutional order flow, risk-premia harvesting, and behavioral herd dynamics.

Below is the definitive technical compendium covering the 16 core indicators analyzed in Session 7:

```
+----------------------------------------------------------------------------------------------------+
|                                THE 16 CORE TECHNICAL INDICATORS                                    |
+----------------------------------------------------------------------------------------------------+
| Category                   | Indicators Included                                                   |
+----------------------------+-----------------------------------------------------------------------+
| Moving Averages & Trend    | (1) SMA / EMA, (2) Guppy Multiple Moving Averages (GMMA),             |
|                            | (13) Hull Moving Average (HMA), (16) Ichimoku Cloud                    |
| Candlestick Architectures  | (3) Japanese Candlesticks & Heikin-Ashi                                |
| Oscillators & Momentum     | (4) Stochastic Oscillator, (5) MACD, (6) Wilder's RSI, (7) CCI        |
| Volatility Bands & Channels| (8) Donchian Channels, (9) Bollinger Bands, (14) Reg Channel,         |
|                            | (15) Keltner Bands & TTM Squeeze                                      |
| Trailing Stops & Reversals | (10) Parabolic SAR (PSAR), (11) Pivot Points, (12) Alligator & Fractals|
+----------------------------------------------------------------------------------------------------+
```

---

### Indicator 1: Simple & Exponential Moving Averages (SMA & EMA)
* **Mathematical Definition:**
  * Simple Moving Average (SMA) over lookback $n$:
    $$SMA_t(n) = \frac{1}{n} \sum_{i=0}^{n-1} P_{t-i}$$
  * Exponential Moving Average (EMA) applying smoothing multiplier $\alpha = \frac{2}{n+1}$:
    $$EMA_t = \alpha \cdot P_t + (1 - \alpha) \cdot EMA_{t-1}$$
* **Trading Application & Dual-EMA System:**
  * Single moving averages lag price. Using a dual-EMA architecture (e.g. 34-period EMA and 60-period EMA):
    * **Long Entry (Golden Cross):** Enter Long when Fast EMA(34) crosses above Slow EMA(60).
    * **Short Entry (Death Cross):** Enter Short when Fast EMA(34) crosses below Slow EMA(60).
* **Limitations:** Prone to severe whip-saws in non-trending, range-bound consolidation markets.

---

### Indicator 2: Guppy Multiple Moving Averages (GMMA)
* **Architectural Formulation (Daryl Guppy):** GMMA separates market participants into two distinct behavioral classes using two families of 6 exponential moving averages:
  * **Short-Term Trader Group (Fast Dynamics):** EMAs with periods {3, 5, 7, 9, 12, 15}. Tracks short-term speculative momentum.
  * **Long-Term Investor Group (Institutional Anchor):** EMAs with periods {30, 35, 40, 45, 50, 60}. Tracks capital flows from institutional pension funds and asset allocators.
* **Interpretation & Tactical Rules:**
  * **Trend Confirmation:** When both groups expand, travel parallel, and maintain substantial spacing between them, a powerful institutional trend is underway.
  * **Trend Compression / Impending Breakout:** When the short-term band compresses and penetrates the long-term band, an structural trend reversal is signaled.
  * **Dip-Buying in Trends:** When the short-term band pulls back into the long-term band but bounces off without penetrating the 60 EMA, it signals an institutional liquidity defense (high-probability trend-following re-entry).

---

### Indicator 3: Japanese Candlesticks & Heikin-Ashi
* **Traditional Candlesticks:** Constructs Open, High, Low, Close (OHLC) bars to reveal intraday battle lines between buyers and sellers (shadows/wicks indicate rejected price discovery).
* **Heikin-Ashi Smoothing Formulation:**
  Heikin-Ashi ("average bar" in Japanese) reconstructs the OHLC matrix to filter high-frequency noise and clarify the underlying trend:
  * $Close_{HA} = \frac{Open + High + Low + Close}{4}$ (Average price of the current bar)
  * $Open_{HA} = \frac{Open_{HA, t-1} + Close_{HA, t-1}}{2}$ (Midpoint of prior HA bar)
  * $High_{HA} = \max(High, Open_{HA}, Close_{HA})$
  * $Low_{HA} = \min(Low, Open_{HA}, Close_{HA})$
* **Trading Application:** A strong uptrend is characterized by consecutive green Heikin-Ashi candles with flat bottoms (no lower shadows). The emergence of lower shadows or shrinking candle bodies warns of trend exhaustion before raw price reverses.

---

### Indicator 4: Stochastic Oscillator (%K & %D)
* **Mathematical Definition (George Lane):**
  Locates where the current closing price sits relative to the total high-low trading range over lookback $n$ (default 14 periods):
  $$\%K = \frac{Close - Low_{14}}{High_{14} - Low_{14}} \times 100$$
  $$\%D = SMA_3(\%K) \quad (\text{The 3-period trigger signal line})$$
* **Trading Application:**
  * **Overbought / Oversold Bands:** $\%K > 80$ indicates overbought; $\%K < 20$ indicates oversold.
  * **Bearish Divergence:** Price prints a higher high, but $\%K$ prints a lower high—signals institutional distribution and imminent downward reversal.
  * **Signal Crossover:** Buy when $\%K$ crosses above $\%D$ while below the 20 oversold threshold.

---

### Indicator 5: MACD (Moving Average Convergence Divergence)
* **Mathematical Formulation (Gerald Appel):**
  * $MACD\text{ Line} = EMA_{12}(P) - EMA_{26}(P)$
  * $Signal\text{ Line} = EMA_9(MACD\text{ Line})$
  * $Histogram = MACD\text{ Line} - Signal\text{ Line}$
* **Trading Rules:**
  * **Zero-Line Cross:** When the MACD line crosses above 0, it confirms that 12-day exponential momentum exceeds 26-day momentum (macro upward bias).
  * **Signal Line Crossover:** Long entry when MACD crosses above Signal Line.
  * **Histogram Momentum Acceleration:** When histogram bars expand positively, momentum is accelerating; when bars begin shrinking back toward zero, take partial profits.

---

### Indicator 6: Wilder's Relative Strength Index (RSI)
* **Mathematical Formulation (J. Welles Wilder):**
  Evaluates internal buying vs. selling momentum over $n$ periods (default 14):
  $$RS = \frac{\text{Exponential Average of } n \text{ periods' Gains}}{\text{Exponential Average of } n \text{ periods' Losses}}$$
  $$RSI = 100 - \left( \frac{100}{1 + RS} \right)$$
* **Trading Rules & Failure Swings:**
  * **Regime Thresholds:** In bull markets, RSI oscillates between 40 and 80 (with 40 acting as support); in bear markets, it oscillates between 20 and 60 (with 60 acting as resistance).
  * **Wilder's Failure Swing:** An RSI top above 70, followed by a pullback, a failed secondary rally below 70, and a subsequent breakdown below the prior swing low provides a high-reliability reversal signal independent of raw price action.

---

### Indicator 7: Lambert's Commodity Channel Index (CCI)
* **Mathematical Formulation (Donald Lambert):**
  Designed to detect cyclical turns in commodities and equities by standardizing the deviation of Typical Price ($TP$) from its moving average:
  $$TP_t = \frac{High_t + Low_t + Close_t}{3}$$
  $$CCI = \frac{TP_t - SMA_n(TP)}{0.015 \times \text{Mean Absolute Deviation}(TP)}$$
  *(The constant 0.015 ensures that ~70% to 80% of all values fall within the $\pm 100$ band).*
* **Trading Rules:**
  * Breakout above $+100$ signals the start of a strong trend phase (aggressive long entry).
  * Re-entry below $+100$ signals exhaustion. Breakdowns below $-100$ trigger short positions.

---

### Indicator 8: Donchian Channels
* **Mathematical Formulation (Richard Donchian / Turtle Traders):**
  * $Upper\text{ Channel} = \max(High_{t-1}, High_{t-2}, \dots, High_{t-n})$
  * $Lower\text{ Channel} = \min(Low_{t-1}, Low_{t-2}, \dots, Low_{t-n})$
  * $Middle\text{ Line} = \frac{Upper\text{ Channel} + Lower\text{ Channel}}{2}$
* **Trading Application (The Trend-Following Archetype):**
  * Enter Long when price exceeds the 20-day High; exit when price falls below the 10-day Low.
  * Channels automatically widen during explosive volatility and compress during consolidations.

---

### Indicator 9: Bollinger Bands
* **Mathematical Formulation (John Bollinger):**
  Adapts volatility envelopes around a 20-day Simple Moving Average using $k=2$ rolling standard deviations:
  $$Middle\text{ Band} = SMA_{20}(P)$$
  $$Upper\text{ Band} = SMA_{20}(P) + 2 \cdot \sigma_{20}(P)$$
  $$Lower\text{ Band} = SMA_{20}(P) - 2 \cdot \sigma_{20}(P)$$
  $$BandWidth = \frac{Upper - Lower}{Middle}$$
* **Trading Rules:**
  * **The Bollinger Squeeze:** When $BandWidth$ drops to historic percentiles, it signals volatility compression preceding massive directional breakouts.
  * **Walking the Bands:** In powerful trends, prices hug the outer bands rather than reverting; mean-reversion tactics must be aborted when band expansion is accelerating.

---

### Indicator 10: Parabolic SAR (PSAR: Stop and Reverse)
* **Mathematical Formulation (J. Welles Wilder):**
  A dynamic trailing stop that accelerates toward price as a trade progresses over time:
  $$SAR_{t+1} = SAR_t + AF \cdot (EP - SAR_t)$$
  * $EP$ (Extreme Point): The highest high reached during the current long trade (or lowest low in a short trade).
  * $AF$ (Acceleration Factor): Begins at 0.02 and increments by 0.02 each time a new $EP$ is established, capping at a maximum of 0.20.
* **Trading Application:** Excellent trailing stop-loss mechanism for trend-following strategies, mathematically enforcing that a position must continuously move in the anticipated direction or be closed.

---

### Indicator 11: Floor Trader Pivot Points
* **Mathematical Formulation (Floor Trader Standard):**
  Computed prior to the market open using the prior session's High ($H$), Low ($L$), and Close ($C$):
  $$Pivot\text{ Point }(PP) = \frac{H + L + C}{3}$$
  * First Resistance & Support:
    $$R1 = 2 \cdot PP - L, \quad S1 = 2 \cdot PP - H$$
  * Second Resistance & Support:
    $$R2 = PP + (H - L), \quad S2 = PP - (H - L)$$
  * Third Resistance & Support:
    $$R3 = H + 2 \cdot (PP - L), \quad S3 = L - 2 \cdot (H - PP)$$
* **Trading Application:** Used by intraday market makers and equity desk traders to set target orders and identify mean-reverting reversal boundaries.

---

### Indicator 12: Bill Williams' Fractal Patterns & Alligator
* **Fractal Geometry:** A 5-bar price pattern where the middle bar possesses the highest high (Bearish Fractal / Resistance) or lowest low (Bullish Fractal / Support).
* **The Williams Alligator (Three Smoothed MAs with Future Displacement):**
  * **Alligator's Jaw (Blue Line):** 13-period SMA smoothed, displaced 8 bars forward (The Balance Line).
  * **Alligator's Teeth (Red Line):** 8-period SMA smoothed, displaced 5 bars forward.
  * **Alligator's Lips (Green Line):** 5-period SMA smoothed, displaced 3 bars forward.
* **Trading Rules:**
  * **Sleeping Alligator:** When the three lines are intertwined, the market is range-bound; do not trade.
  * **Awakening & Feeding:** When Green crosses above Red and Blue, and all three expand upward, enter long on a breakout of the most recent bullish fractal.

---

### Indicator 13: Hull Moving Average (HMA)
* **Mathematical Formulation (Alan Hull):**
  Solves the classic dilemma between lag reduction and curve smoothness by using weighted moving averages (WMA) of halved and full periods, followed by a square-root smoothing filter:
  $$HMA_n = WMA_{\sqrt{n}} \left( 2 \cdot WMA_{n/2}(P) - WMA_n(P) \right)$$
* **Engineering Significance:** HMA effectively removes almost all phase lag while completely preserving the smoothness of the curve. Turning points in HMA slope provide exceptionally early trend-reversal alerts without the excessive noise of standard fast EMAs.

---

### Indicator 14: Linear Regression Channel (Gilbert Raff)
* **Mathematical Formulation:**
  Fits a least-squares linear regression line $y = mx + b$ through closing prices over lookback $N$:
  * Central Line: The equilibrium trendline.
  * Upper & Lower Channels: Parallel lines placed at $\pm k$ standard deviations (or maximum price distance) from the central trendline.
* **Trading Application:** Measures extreme overbought/oversold excursions within a trending channel. Used for statistical mean-reversion trading (selling the upper channel, buying the lower channel) with an automatic exit when price reverts to the central regression axis.

---

### Indicator 15: Keltner Bands & The "TTM Squeeze"
* **Keltner Channels (Chester Keltner / Linda Raschke):**
  $$Middle = EMA_{20}(P)$$
  $$Upper = EMA_{20}(P) + 1.5 \cdot ATR_{10}(P)$$
  $$Lower = EMA_{20}(P) - 1.5 \cdot ATR_{10}(P)$$
* **The TTM Squeeze Integration (John Carter):**
  * **The Squeeze Setup:** When Bollinger Bands ($2\sigma$) contract completely *inside* the Keltner Channels (1.5 ATR), volatility has compressed to an unsustainable extreme ("the spring is coiled").
  * **The Fire Signal:** The moment the Bollinger Bands expand back *outside* the Keltner Channels, the squeeze has "fired." Combine with momentum oscillators (e.g. MACD or Hull slope) to enter explosively in the direction of the expansion.

---

### Indicator 16: Ichimoku Kinko Hyo (Ichimoku Clouds)
* **Architectural Formulation (Goichi Hosoda):**
  A comprehensive trend-following visual system consisting of 5 lines:
  * **Tenkan-sen (Conversion Line):** $\frac{\text{Highest High} + \text{Lowest Low}}{2}$ over past 9 periods.
  * **Kijun-sen (Base Line):** $\frac{\text{Highest High} + \text{Lowest Low}}{2}$ over past 26 periods.
  * **Senkou Span A (Leading Span A):** $\frac{Tenkan + Kijun}{2}$, plotted **26 periods ahead**.
  * **Senkou Span B (Leading Span B):** $\frac{\text{Highest High} + \text{Lowest Low}}{2}$ over past 52 periods, plotted **26 periods ahead**.
  * **Chikou Span (Lagging Span):** Current Close plotted **26 periods backward**.
  * **Kumo (The Cloud):** The shaded region between Senkou Span A and Senkou Span B.
* **Trading Rules:**
  * **Bullish Regime Filter:** Price trading above the Kumo Cloud confirms an uptrend; the cloud acts as dynamic forward support.
  * **TK Cross:** Buy when Tenkan-sen crosses above Kijun-sen, provided the cross occurs above the Cloud and is confirmed by Chikou Span trading above past price.

---

## 4. "The Fed Above Tech & Fund Analysis": Macro Monetary & Fiscal Policy Framework

A critical takeaway from Session 7 is that technical indicators and micro-fundamentals are subservient to sovereign policy. The Federal Reserve and the US Treasury Department hold the ultimate power to expand or destroy liquidity in the global capital markets.

### 4.1 The Brimmer & Sinai Monetary-Fiscal Policy Mix
In their landmark American Economic Review analysis, Andrew Brimmer and Allen Sinai formalized the **Four Monetary-Fiscal Policy Mixes**:

```
+----------------------------------------------------------------------------------------------------+
|                         THE BRIMMER & SINAI 4 POLICY MIX MATRIX                                    |
+------------------------------------+---------------------------------------------------------------+
| Policy Regime                      | Macroeconomic Mechanics & Market Impact                       |
+------------------------------------+---------------------------------------------------------------+
| 1. Loose Money / Loose Fiscal      | High inflation risk, surging nominal GDP, explosive rallies   |
|    (Easy-Easy)                     | in equities and commodities; sovereign debt expands rapidly.  |
| 2. Tight Money / Loose Fiscal      | "Reaganomics" (1981-85) & Post-Covid Reshoring: High interest  |
|    (Tight Money - Loose Fiscal)    | rates fight inflation while Treasury runs massive deficits;   |
|                                    | soaring US Dollar, high real rates, pressure on global debt.  |
| 3. Tight Money / Tight Fiscal      | Aggressive demand destruction to crush structural inflation;  |
|    (Austerity Regime)              | high real yields, liquidity drain; severe pressure on stocks. |
| 4. Loose Money / Tight Fiscal      | "Clinton Boom" (1990s): Low interest rates stimulate private  |
|    (Easy Money - Tight Fiscal)     | investment while fiscal consolidation balances the budget;    |
|                                    | spectacular multi-year bull market in equities.               |
+------------------------------------+---------------------------------------------------------------+
```

### 4.2 The US Net Liquidity Leading Indicator Formula
The headline Fed Balance sheet size alone is misleading because cash held by the government or parked overnight does not circulate in the financial system. The institutional formula for **US Net Domestic Liquidity** is:

$$\text{US Net Liquidity} = \text{Fed Total Assets (Treasuries + MBS)} - \left( \text{TGA} + \text{RRP} \right)$$

```
Where:
- Fed Total Assets: Securities held outright (FRED: TREAST + WSHOMCB)
- TGA: Treasury General Account (Treasury's checking account at the Fed; FRED: WDTGAL)
- RRP: Overnight Reverse Repurchase Agreements (Cash drained from money markets; FRED: WLRRAL)
```

**Real Market Transmission:** When the Treasury spends down the TGA or market participants draw down the Reverse Repo facility, cash is injected directly into commercial bank reserves, **acting as an immediate liquidity booster for the S&P 500**. Conversely, rebuilding the TGA drains liquidity from risk assets.

### 4.3 The Fed Pivot Trigger: When Does the Fed Pause or Pivot?
* **What the Fed Says:** "We will pivot when inflation returns sustainably to 2%."
* **What the Fed Actually Does:** The Fed pivots when the **US Treasury market breaks**:
  * Sovereign debt is the fundamental collateral backing the global financial banking architecture.
  * When Treasury liquidity vanishes (indicated by surges in Primary Dealer "Fails to Deliver" published by the NY Fed), sovereign debt auctions fail or require emergency Fed intervention (such as Treasury buybacks, Operation Twist, or adjusting Supplementary Leverage Ratios (SLR)).

---

## 5. Intermarket Analysis: John Murphy Framework & Market Regimes

Intermarket analysis examines the structural relationships and capital flows connecting the four global asset pillars: **Bonds, Equities, Commodities, and Currencies**.

### 5.1 Global Asset Class Scales
```
+----------------------------------------------------------------------------------------------------+
|                               GLOBAL FINANCIAL MARKET SCALES (2023-2024)                           |
+----------------------------+-----------------------+-----------------------------------------------+
| Asset Class                | Market Scale          | Primary Market Tracking Vehicles              |
+----------------------------+-----------------------+-----------------------------------------------+
| 1. Bond Market             | ~$133 Trillion Global | TNX (10-Yr Yield), IEF (7-10 Yr), TLT (20+ Yr)|
| 2. Stock Market            | ~$115 Trillion Global | SPX, SPY, QQQ, Dow Jones Industrial Average   |
| 3. Currency Market (Forex) | ~$7.5 Trillion DAILY  | DXY (US Dollar Index), UUP ETF                |
| 4. Commodities Market      | ~$20 Trillion Annual  | CRB Index, DBC ETF, Crude Oil, Copper, Gold   |
+----------------------------+-----------------------+-----------------------------------------------+
```

### 5.2 The Three Intermarket Regimes & The Yen Carry Trade
```
+----------------------------------------------------------------------------------------------------+
|                               THE THREE HISTORICAL INTERMARKET REGIMES                             |
+------------------------------------+---------------------------------------------------------------+
| Macro Regime                       | Structural Intermarket Dynamic & Correlation Matrix           |
+------------------------------------+---------------------------------------------------------------+
| Regime 1: Inflation / Disinflation | Positive Stock-Bond Correlation: High inflation makes rising  |
| (1970 – 2002)                      | bond yields toxic for stocks; bond prices and stocks rally    |
|                                    | together during disinflation.                                 |
| Regime 2: Deflation Worries        | Negative Stock-Bond Correlation: Yields collapse; Treasuries  |
| (2002 – 2020)                      | serve as the ultimate safe haven during equity crashes.        |
|                                    | Driven by the $4 Trillion Yen Carry Trade (borrowing 0% Yen   |
|                                    | to buy US Treasuries, anchoring global yield deflation).       |
| Regime 3: Inflation Return         | Stock-Bond Positive Correlation Restored: T5YIE > 2.5%;       |
| (2022 – Present)                   | Fed rate hikes cause stocks and long bonds (TLT) to crash     |
|                                    | simultaneously; safe asset collapses to short bills (SHY/BIL).|
+------------------------------------+---------------------------------------------------------------+
```

### 5.3 The Canonical Business Cycle Peak Order
Across classic macroeconomic credit expansions, capital rotates across asset classes in a predictable sequential order:

$$\text{Bond Prices Peak First} \longrightarrow \text{Stock Prices Peak Second} \longrightarrow \text{Commodities Peak Last}$$

* **Mechanism:** As the economy overheats, the Fed hikes rates; rising yields cause **Bond prices to peak and decline first**. Corporate profits remain resilient, allowing **Stocks to continue rising**. Eventually, soaring raw material costs and interest rates squeeze margins, driving **Commodities to peak last** just before a recession.

### 5.4 Key Leading Cross-Market Ratios
1. **CRB / USB Ratio (Commodities to 30-Year Treasuries):**
   * Coincident indicator of inflation and economic expansion. When this ratio trends up, inflationary expansion favors industrial cyclicals over long-duration debt.
2. **UST / SPX Ratio (10-Year Treasury Price to S&P 500):**
   * When the UST/SPX ratio is falling, capital is rotating aggressively out of bonds and into equities, signaling high risk-appetite and strong equity bull regimes.

---

## 6. Capital Management: Position Sizing & The Kelly Criterion

A strategy with a positive statistical edge can still lead to bankruptcy if position sizing is poorly calibrated. Session 7 introduces the **Kelly Criterion** (from John Kelly's 1956 Bell Labs paper and William Poundstone's *Fortune's Formula*):

### Mathematical Formulation of the Kelly Fraction ($f^*$):
For a trading strategy with binary win/loss outcomes:
$$f^* = \frac{b \cdot p - q}{b}$$

```
Where:
- f*: The optimal fraction of total capital to risk on the trade.
- b: The payoff ratio (Average Win / Average Loss).
- p: The probability of a winning trade (Win Rate).
- q: The probability of a losing trade (q = 1 - p).
```

### Real Market Constraints & Fractional Kelly
* **The Peril of Full Kelly:** Full Kelly maximizes the expected geometric growth rate of wealth asymptotically, but suffers from extreme portfolio volatility and catastrophic drawdowns (>50% to 70%).
* **Fractional Kelly (Half-Kelly: $0.5 \cdot f^*$):** Institutional quantitative desks deploy Half-Kelly or Quarter-Kelly, capturing 75% of the growth rate while slashing portfolio drawdowns by over 50%, guaranteeing mathematical survival across non-normal fat-tailed return distributions.

---

## 7. Master Synthesis & Exam Review Matrix

```
+----------------------------------------------------------------------------------------------------------------------------------+
|                                    APS1051 SESSION 7 MASTER INTEGRATION CHEAT SHEET                              |
+----------------------+------------------------------------------+----------------------------------------------------------------+
| Dimension            | Core Concept                             | Practical Application & Rule                                   |
+----------------------+------------------------------------------+----------------------------------------------------------------+
| Fundamental Analysis | 20 Economic Reports                      | Track surprises against consensus; NFP, CPI, ISM are top movers.|
| Macro Matrix         | Cross-Asset Reaction Scoring             | Sum directional scores to establish macro bias on Gold and USD.|
| Monetary Policy      | US Net Liquidity Formula                 | Net Liquidity = Fed Assets - (TGA + RRP); leads S&P 500 moves. |
| Fed Pivot            | Sovereign Collateral Failure             | Watch NY Fed Primary Dealer Treasury fails and Repo stress.    |
| Intermarket Sequence | Murphy Peak Order                        | Bonds peak -> Stocks peak -> Commodities peak.                 |
| Stock-Bond Regime    | T5YIE 2.5% Threshold                     | T5YIE < 2.5% -> TLT safe; T5YIE > 2.5% -> SHY / cash safe.    |
| Technical Trend      | Hull Moving Average (HMA)                | HMA removes lag via WMA(2*WMA(n/2) - WMA(n), sqrt(n)).         |
| Volatility Setup     | TTM Squeeze                              | Bollinger Bands inside Keltner Channels -> explosive breakout. |
| Mean Reversion       | Linear Regression Channel                | Buy lower channel, sell upper channel, target central slope.   |
| Position Sizing      | Fractional Kelly Criterion               | Deploy f* = (bp - q) / b at half-scale to prevent ruin.        |
+----------------------+------------------------------------------+----------------------------------------------------------------+
```
