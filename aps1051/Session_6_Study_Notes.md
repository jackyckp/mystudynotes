# APS1051: Session 6 Study Notes (English)
**Course:** APS1051: Portfolio Management under Real Market Constraints  
**Institution:** University of Toronto | Master of Engineering (ELITE)  
**Instructors:** Sabatino Costanzo & Loren Trigo  
**Session Theme:** **Strategy #3 of 5: The Rotational Momentum Portfolio Management Strategy (ETF Sector Rotation & Adaptive Asset Allocation)** — harnessing the momentum anomaly across equities and fixed income, calibrating lookback and holding windows via the 3D Sharpe Ratio Surface ("Smooth Summit" rule), managing inflation-driven stock-bond correlation shifts (TLT vs. SHY & UUP), and enforcing multi-tier risk controls (Time Laddering, 200 SMA Cash Filter, Trailing Stop-Loss, and White's Reality Check).

---

### Source Materials Used
* `S6A`: `ZZZZZZZ0 README FIRST (INTRO TO SESSION 6).docx`
* `S6A`: `1 PPP THE ROTAT MOMENTUM PORTF MNGMNT STRATEGY (UPDATED).pptx` (47 slides)
* `S6A`: `1 COMMENTS ON PPP THE ROTAT MOMENTUM PORTF MNGMNT STRATEGY.pdf` (11 pages)
* `S6A`: `2 README AFTER 1 PPP.docx` (Ranking model & Laddering risk management)
* `S6A`: `3 (ROT MOM PORTF MNGMNT STRATEGY TRACK RECORD UPDATE).pdf` (Multi-decade equity curve verification)
* `S6A`: `4 README BEFORE 5 PPP.docx` (3D Sharpe Ratio Surface & Day-of-the-Week effect)
* `S6A`: `5 PPP HOW TO USE THE ROTATIONAL MOMENTUM & SHARPE SURFACE PROGRAMS.pptx` (18 slides)
* `S6A`: `2 COMMENTS ON HOW TO USE THE ROTAT MOM & SHARPE SURFACE PROGRAMS.pdf` (11 pages)
* `S6D`: `README (MOMENTUM HOMEWORK)_.docx`, `FixYahoo.ipynb`, `RotationalMomentumWFreqFunc.ipynb`, `Rotational_Momentum_and_3D_Graph_Weekdays.ipynb`, `20ETFPortfolioHomeworkExample`

> **Notation Note:** Clean plain-text mathematical notation is enforced throughout this document (no raw LaTeX dollar signs), ensuring direct readability and seamless export.

---

## 0. The One-Page Big Picture

Strategy #1 (Modified Markowitz / CAA, Sessions 2–3) optimizes static weights with a short lookback. Strategy #2 (Fundamental Funnel & Regression Channel, Session 5) trades oscillations of value-screened individual stocks.  
**Strategy #3 (Rotational Momentum / Adaptive Asset Allocation)** operates at the **macro sector and asset-class level**:

```mermaid
flowchart TD
    subgraph DataEngine["1. Data Ingestion & Ordering (FixYahoo)"]
        A["Download ETF Universe<br>(S&P Sectors + Treasury Maturities)"] --> B["Rightmost Column Rule:<br>Safest Cash/Bond Asset (SHY or TLT)"]
        B --> C["Inflation Regime Check (T5YIE):<br>Negative vs. Positive Stock-Bond Correlation"]
    end
    subgraph RankingEngine["2. Multi-Factor Ranking Engine"]
        D["Short-Term Return (A-periods = 20d)<br>Rank High to Low"] 
        E["Long-Term Return (B-periods = 66d)<br>Rank High to Low"] 
        F["Annualized Volatility (S-periods = 20d)<br>Rank Low to High (Vol is negative)"]
        D & E & F --> G["Multi-Factor Weighted Rank:<br>Score = 0.3(Rank_A) + 0.4(Rank_B) + 0.3(Rank_Vol)"]
    end
    subgraph Execution["3. Rotational Execution & Calibration"]
        G --> H["Select Top-1 ETF<br>Hold for Period Y (Frequency)"]
        H --> I["3D Sharpe Ratio Surface Calibration:<br>Find Smooth Differentiable Summit (X, Y)"]
    end
    subgraph RiskControl["4. Multi-Layer Tactical Risk Overlays"]
        I --> J["Time Laddering (Staggered Capital)"]
        I --> K["Cash Filter (200 SMA on Selected Asset)"]
        I --> L["Trailing Stop-Loss / Drawdown Filter"]
        I --> M["White's Reality Check (p-value < 0.10)"]
    end
    C --> D
```

**Why does this work?**  
1. **The Momentum Anomaly:** Trending assets tend to continue in motion over 1- to 12-month horizons (acknowledged by Fama & French).  
2. **Sector Elimination:** Investing in industry ETFs eliminates single-stock bankruptcy and fraud risk while capturing 100% of the underlying industry rally.  
3. **Adaptive Capital Re-allocation:** Capital dynamically leaves deteriorating sectors and flows to structural market leaders, moving completely into cash/Treasuries during systemic crises.

---

## 1. The Core Foundations of Rotational Momentum

### 1.1 The Keynesian Intuition & The Ivy Portfolio Archetype
* **The Keynes Anecdote:** John Maynard Keynes famously noted that rather than predicting cyclical bond market turning points, he waited until bonds demonstrably started to rise, and only then bought them. Rotational momentum systematizes this principle: do not predict; **follow confirmed relative strength**.
* **The Ivy Portfolio Model (Mebane Faber):** Ivy League endowments (Yale, Harvard, Princeton) achieved multi-decade alpha by combining non-correlated asset classes with momentum rotation and moving-average risk filters. Strategy #3 provides an institutional quantitative implementation of this framework.
* **Why ETFs Instead of Single Stocks?**
  * When picking individual large-cap "blue chips," an investor targets sector representativeness.
  * When picking small-cap stocks, an investor seeks growth potential within that sector.
  * **The ETF Compromise:** An industry ETF contains both large compounders and small-cap high-growth firms, completely eliminating idiosyncratic single-stock blowups while capturing pure industry momentum.

### 1.2 The Binary Rotational Toy Model: SPY vs. TLT / SHY
Consider the simplest rotational system:
* Two candidate assets: **SPY** (Equities) and **TLT** (Long-term U.S. Treasuries, or **SHY** for short-term).
* Rebalancing Frequency: Every 2 to 18 weeks (e.g., bi-weekly or quarterly).
* Decision Rule: Compare the quarterly performance of SPY vs. TLT/SHY. Place **100% of capital into whichever asset has the higher momentum score**.
* **Empirical Result:** Despite its extreme simplicity, this dual-asset rotation delivers an exceptional historical equity curve, participating in equity bull markets while rotating into fixed income during equity drawdowns (such as 2000–2002 and 2008).

---

## 2. The Inflation Regime Shift: Stock-Bond Correlation & Safe Asset Selection

A fundamental contribution of the Session 6 updated curriculum is recognizing that **the stock-bond correlation is non-stationary and strictly governed by macroeconomic inflation**:

```
5-Year Breakeven Inflation Rate = T5YIE (FRED Series)
```

| Inflation Regime | Macro Condition | 90-Day Rolling Corr(SPY, TLT) | Safe-Haven Asset to Use | Dollar Exposure (UUP) |
| :--- | :--- | :--- | :--- | :--- |
| **Low Inflation Regime** (`T5YIE < 2.5%`) | Stable prices, disinflation, growth shocks | **Negative (`< 0`)** (Flight-to-Safety active) | **`TLT`** (20+ Year Long Treasury) | Not required |
| **High Inflation Regime** (`T5YIE > 2.5%`) | High inflation, aggressive central bank rate hikes | **Positive (`> 0`)** (Stocks and Bonds crash together) | **`SHY`** (1–3 Year Short Treasury) or **`BIL`** / **`SGOV`** | **Include `UUP`** (Bullish US Dollar ETF) |

### Real Market Constraint Takeaway:
* **The 2022 Failure of TLT:** Between 2016 and 2021, inflation was low (`T5YIE < 2.5%`), making TLT a phenomenal safe haven during market selloffs. However, during 2022–2025, inflation spiked above 2.5%. The Federal Reserve aggressively hiked rates. Long-duration bonds suffered catastrophic losses alongside equities (positive correlation).
* **The Engineering Fix:** In high-inflation regimes, long-duration bonds (`TLT`) are toxic safe assets. The safe asset **must be collapsed to ultra-short duration (`SHY` or `BIL`/`SGOV`)**, and **`UUP` (US Dollar Index Bullish Fund)** should be included because rising rates drive global capital into the US Dollar.

---

## 3. The Multi-Factor Ranking Architecture

Rather than relying purely on simple price returns, the robust institutional system evaluates each ETF along a **three-dimensional quality matrix**:

### 3.1 The Three Core Factors
1. **Factor A — Short-Term Momentum ($R_A$):**
   * Window: `Aperiods` (default = 20 trading days $\approx$ 1 month).
   * Direction: Higher return is better (Ranked High to Low, Rank 1 = highest return).
2. **Factor B — Long-Term Momentum ($R_B$):**
   * Window: `Bperiods = 3 * Aperiods + ((3 * Aperiods) // 20) * 2` (default = 66 trading days $\approx$ 3 months).
   * Direction: Higher return is better (Ranked High to Low, Rank 1 = highest return).
3. **Factor S — Short-Term Volatility ($\sigma_S$):**
   * Window: `Speriods = Aperiods` (20 trading days).
   * Definition: Annualized standard deviation of daily percentage returns:
     ```
     Annualized Volatility = Rolling_Std(daily_returns, window=20) * sqrt(252)
     ```
   * Direction: Volatility is viewed as a risk penalty. Lower volatility is better (Ranked Low to High, Rank 1 = lowest volatility).

### 3.2 Calculating the Composite Weighted Rank
Each ETF is assigned an integer rank across all three metrics. The composite score is computed via linear weighting:

```
Composite Rank = (ShortTermWeight * Rank_A) + (LongTermWeight * Rank_B) + (ShortTermVolatilityWeight * Rank_Vol)
```
* **Default Weights in Python Script:**
  * `ShortTermWeight` = 0.30 (or 0.40 depending on version)
  * `LongTermWeight` = 0.40 (or 0.30)
  * `ShortTermVolatilityWeight` = 0.30 (or 0.40)
  * Constraint: Weights must sum to 1.0.
* **Tie-Breaking Rule:**
  * If two ETFs have identical composite ranks, the tie is awarded to the factor with the highest individual weighting.
  * If factor weights are identical, the tie is awarded to the first non-zero weighted factor in sequence ($R_A$, then $R_B$, then Volatility).

### 3.3 Walkthrough Table Example

| ETF Symbol | 3-Month Return ($R_B$) | 20-Day Return ($R_A$) | 20-Day Volatility ($\sigma_S$) | Rank $R_B$ (40%) | Rank $R_A$ (30%) | Rank Vol (30%) | Weighted Score Calculation | Overall Rank |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **AAA** | +7.0% | +17.0% | 16.0% | 2 | 1 | 2 | (0.40 * 2) + (0.30 * 1) + (0.30 * 2) = **1.70** | **#1 (Selected)** |
| **BBB** | +24.0% | +11.0% | 23.0% | 1 | 2 | 3 | (0.40 * 1) + (0.30 * 2) + (0.30 * 3) = **1.90** | **#2** |
| **CCC** | +6.0% | +5.0% | 5.0% | 3 | 3 | 1 | (0.40 * 3) + (0.30 * 3) + (0.30 * 1) = **2.40** | **#3** |

*Result:* **AAA** is selected and held for the upcoming holding period because its combined score (1.70) is the lowest numerical rank (top quality), balancing strong short-term acceleration with moderate volatility.

---

## 4. Hyperparameter Optimization: The 3D Sharpe Ratio Surface

In static quantitative models, analysts arbitrarily pick a lookback window (e.g., 60 days) and a holding period (e.g., 2 weeks). In Session 6, this is replaced by the **Sharpe Ratio 3D Surface Program (`Rotational_Momentum_and_3D_Graph_Weekdays.ipynb`)**:

```
z = Sharpe_Ratio(x, y)
where:
  x = Lookback Period (weeks or days)
  y = Holding Period (weeks or days)
  z = Annualized 5-Year Sharpe Ratio
```

### 4.1 The "Smooth Summit" Rule vs. The "Pointy Peak" Trap
When generating the 3D manifold (visualized via `ax.plot_trisurf`), the surface resembles a colored topography (yellow/orange = high Sharpe ratio, blue/purple = low Sharpe ratio):

```
         "Pointy Peak" (Fragile Overfit)                 "Smooth Summit" (Robust Plateau)
                   /\                                              /-------------\
                  /  \                                            /               \
                 /    \                                          /     OPTIMAL     \
                /  *   \                                        /     SELECTION     \
          -----/        \-----                            -----/                     \-----
         (Tiny shift -> Crash)                           (Market shifts -> Still in yellow)
```

1. **The Fragility of Pointy Peaks:** A sharp, isolated needle in parameter space indicates severe **overfitting** (data snooping). Because the historical manifold is a "slow-moving wavy ocean" that shifts slightly with every new day of price data, an isolated spike will drift into negative blue territory out-of-sample.
2. **The Robustness of Differentiable Plateaus:** An engineering portfolio manager must seek a **wide, flat, smooth yellow plateau**. Even if the market environment shifts over the next 6 to 12 months, the parameter set remains firmly inside the high-Sharpe yellow zone.

### 4.2 The Day-of-the-Week Rebalancing Effect
A remarkable empirical discovery highlighted in `README BEFORE 5 PPP` and Slide 16 is that **the day of the week on which portfolio rebalancing is executed dramatically alters the entire Sharpe surface**:
* **Fridays (`W-FRI`) vs. Wednesdays (`W-WED`):**
  * Rebalancing on **Fridays** generates a broad, robust, stable yellow plateau that maintains its topological integrity over multi-year rolling periods.
  * Rebalancing on **Wednesdays** produces narrow, isolated, pointy peaks surrounded by steep drop-offs into deep blue.
* **Economic Drivers:** Options expiration cycles (standardized on Fridays), institutional weekly index rebalancing, institutional cash flows, and weekend information absorption create structural liquidity and pricing patterns that favor Friday rebalancing.

---

## 5. Proprietary Risk-Management Overlays

To prevent catastrophic drawdowns when market trends suddenly exhaust or reverse, Strategy #3 incorporates **four active risk-management layers**:

### 5.1 Layer 1: Time Laddering (Staggered Asset Allocation)
* **The Problem:** Momentum requires time to build up (e.g., a 2-week to 4-week holding period is optimal). However, holding 100% of capital in a single ETF for 2–4 weeks exposes the fund to severe adverse intra-period drawdowns.
* **The Solution (Ladder-Diversification):** Atomize the capital along the **time dimension**:
  * Divide capital into two equal halves (Portion A = 50%, Portion B = 50%).
  * Rebalance **Portion A** on Weeks 1 and 3 of the month.
  * Rebalance **Portion B** on Weeks 2 and 4 of the month.
* **The Mathematical Effect:**
  * Every single week, exactly 50% of the portfolio is fresh and re-evaluated against the latest momentum.
  * Yet, every asset position remains invested for a full 2-week momentum horizon.
  * **Result:** Slashes portfolio volatility and peak drawdown without truncating momentum compounding!

```
Laddering Architecture (2-Week Holding Atomized to 1-Week Shifts):
Week:       W1       W2       W3       W4       W5       W6
Portion A: [Asset X -------] [Asset Z -------] [Asset W -------]
Portion B:          [Asset Y -------] [Asset Q -------] [Asset R -------]
Combined:   50% X    50% X    50% Z    50% Z    50% W    50% W
                     50% Y    50% Y    50% Q    50% Q    50% R
```

### 5.2 Layer 2: The Moving-Average Cash Filter (Rightmost Column Rule)
* **The Ordering Requirement:** In the input CSV files generated by `FixYahoo.py`, the **rightmost column must always be the safe-haven cash/bond asset** (`SHY` or `TLT`).
* **Trigger Mechanism:**
  ```python
  if CashFilter == 1:
      if Current_Price(selected_ETF) >= 200_SMA(selected_ETF):
          Invest in selected_ETF
      else:
          Invest in StandsForCash (SHY / rightmost column)
  ```
* When an equity sector tops out and breaks below its 200-day simple moving average, the system refuses to hold it, diverting capital into short-term Treasury cash until market breadth recovers.

### 5.3 Layer 3: Trailing Stop-Loss & Drawdown (DD) Filters
* As presented in Slides 43–47, the advanced rotational script includes a dynamic trailing drawdown filter:
  * Triggers an immediate exit to cash if the active ETF experiences an intra-holding drawdown exceeding a calibrated threshold (e.g., -5% or -8%).
  * Combining the **DD Filter + 200 SMA Filter** completely eliminates massive left-tail crash drawdowns (e.g., preserving capital through the 2008 Lehman collapse and March 2020 COVID shock).

### 5.4 Layer 4: Statistical Validation via White's Reality Check
* Integrated directly into the script (`WhiteRealityCheckFor1.py`).
* Tests whether the generated equity curve's Sharpe ratio is statistically significant against 1,000 bootstrap simulations of detrended price series:
  ```
  p-value < 0.10  (Required to confirm genuine quantitative edge, not data mining luck)
  ```

---

## 6. Practical Implementation & Homework 6 Architecture

### 6.1 The Standard ETF Universes (Built into `FixYahoo.ipynb`)
1. **The 10 S&P 500 Macro Sectors:**
   * `XLB` (Materials), `XLE` (Energy), `XLF` (Financials), `XLI` (Industrials), `XLK` (Technology), `XLP` (Consumer Staples), `XLU` (Utilities), `XLV` (Healthcare), `XLY` (Consumer Discretionary), `XRT` (Retail) + `SHY`
2. **The 20+ Industrial Sub-Sectors:**
   * `FDN` (Internet), `IBB` (Biotech), `IEZ` (Oil Services), `IGV` (Software), `IHE` (Pharma), `IHF` (Healthcare Providers), `IHI` (Medical Devices), `ITA` (Aerospace/Defense), `ITB` (Home Construction), `IYJ` (Industrial Goods), `IYT` (Transport), `IYW` (Technology), `IYZ` (Telecom), `KBE` (Bank), `KCE` (Capital Markets), `KIE` (Insurance), `PBJ` (Food/Beverage), `PBS` (Media), `SMH` (Semiconductors), `VNQ` (Real Estate) + `SHY`
3. **The 7 Fixed Income Maturity Buckets:**
   * `BIL` (1–3 Month T-Bills / Cash), `SHY` (1–3 Year Short Treasury), `IEI` (3–7 Year Intermediate), `IEF` (7–10 Year Benchmark), `TLH` (10–20 Year Long), `TLT` (20+ Year Ultra-Long), `TIP` (TIPS Inflation-Protected)

### 6.2 Executing the Three Client Homework Combos

```
Combo 1: Direct Binary Rotation [SPY vs. SHY] (Single Rotational Run)
Combo 2: 10 Sector ETFs Rotation + 3 Treasury Bond ETFs Rotation
Combo 3: 20+ Industrial Sector ETFs Rotation + 7 Treasury Maturity ETFs Rotation
```

#### Blending Stock & Bond Curves into the Combined Equity Curve:
1. Run the Python rotation script separately on the Equity universe and the Bond universe.
2. The program outputs cumulative portfolio returns in `Results/dfPRR.csv` under **Column `I`** (Investment / Cumulative Wealth).
3. In Excel, align rows by date and compute the weighted sum according to the client's risk mandate:
   ```
   Combo_Wealth(t) = [w_stock * Equity_Curve_Stock(t)] + [w_bond * Equity_Curve_Bond(t)]
   ```

| Investor Profile | Equity Allocation ($w_{\text{stock}}$) | Fixed Income Allocation ($w_{\text{bond}}$) | Characteristic & Objective |
| :--- | :--- | :--- | :--- |
| **Aggressive Growth** | **70%** (or 60%) | **30%** (or 40%) | Maximum capital expansion; tolerates moderate interim volatility |
| **Balanced** | **60%** | **40%** | Classic institutional endowment profile; balanced growth and defense |
| **Risk-Neutral** | **50%** | **50%** | Equal risk parity weighting; smooth, steady compounding |
| **Conservative** | **40%** | **60%** | Capital preservation priority; low drawdown risk |
| **Risk-Averse** | **30%** | **70%** | Ultra-defensive; principal protection with short-duration yield |

---

## 7. Strategic Pitfalls & Engineering Best Practices

1. **The Order of Assets Pitfall:** Failing to place the cash asset (`SHY` / `TLT`) as the **final, rightmost column** in the DataFrame will corrupt the cash filter and mean-reversion logic, causing the algorithm to buy a risky sector ETF when attempting to de-risk.
2. **Frequency Notation Formatting:** In pandas, `18W-FRI` denotes an 18-week holding period rebalanced strictly on Fridays. Using generic calendar frequencies (`18W`) without designating the weekday introduces erratic rebalancing timestamps.
3. **Data Snooping & Needle Overfitting:** Never select the absolute highest coordinate $(x, y)$ on the 3D Sharpe surface if it appears as an isolated needle. Always select the geometric center of a wide, contiguous yellow plateau.
4. **Inflation Blindness:** Never deploy `TLT` as a safe haven when 5-year breakeven inflation `T5YIE > 2.5%`. Enforce `SHY` or `BIL` to prevent simultaneous stock-bond equity drawdowns.

---

## 8. Quick Revision Card: Master Hyperparameter & Formula Matrix

| Component | Code Parameter | Default / Recommended Value | Practical Role & Institutional Rationale |
| :--- | :--- | :--- | :--- |
| **Short-Term Window** | `Aperiods` | `20` (trading days) | Captures 1-month price momentum acceleration |
| **Long-Term Window** | `Bperiods` | `66` (trading days) | Captures 3-month macro trend momentum persistence |
| **Volatility Window** | `Speriods` | `20` (trading days) | Penalizes erratic, high-volatility sector spikes |
| **Factor Weights** | `ShortTermWeight`, `LongTermWeight`, `VolWeight` | `0.30`, `0.40`, `0.30` | Balances trend persistence ($R_B$) with risk screening ($\sigma_S$) |
| **Rebalancing Schedule** | `Frequency` | `18W-FRI` (or `2W-FRI`, `4W-FRI`) | Friday rebalancing captures optimal weekly liquidity structure |
| **Cash Filter Threshold** | `MAperiods` | `200` (moving average) | Prevents holding sectors in a confirmed bear market |
| **Designated Safe Asset** | `StandsForCash` | `"SHY"` (or `"TLT"`) | Rightmost column in DataFrame; capital parking asset |
| **Execution Delay** | `Delay` | `1` (instantaneous) or `2` (T+1) | Realistic execution buffer; accounts for next-day market open |
| **Surface Calibration** | `ax.plot_trisurf` | Smooth Yellow Plateau | Prevents parameter overfitting via the "Smooth Summit" rule |
| **Time Diversification** | Laddering | 50% bi-weekly split | Halves holding risk while preserving 2-week momentum build-up |
| **Statistical Test** | `WhiteRealityCheckFor1` | `p_value < 0.10` | Confirms alpha is statistically genuine, not random luck |
