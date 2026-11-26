# APS1051: Portfolio Management under Real Market Constraints
## Session 9 Study Notes (English)

**Course:** APS1051: Portfolio Management under Real Market Constraints  
**Session Theme:** **Strategy #4 — Statistical Arbitrage & Pairs Trading under Real Market Constraints: Market Non-Randomness (Lo & MacKinlay Variance Ratio Test), Rules Testing & Data-Mining Defense (White's Reality Check), Regression Channel Pairs Engine (`ReversionNoLoop` / `ReversionYesLoop`), Cointegration, Half-Life, Dollar-Neutral Accounting, and Machine-Learning Pair Discovery**

---

### Source Materials Synthesized
* `S9 B PRESENT`: `S.9 A README FIRST (MOD).docx`
* `S9 B PRESENT / Part 1`: `PART 1 PRESENTATION (RATIONALE).pptx` (194 slides, Discussions 1–8)
* `S9 B PRESENT / Part 2`: `A HOW TO USE THE PROGRAM RegressionChannel2AssetTrading.pptx` (33 slides), `B COMMENTS ON RegressionChannel2AssetTrading.pdf` / `RegressionChannel2AssetTrading_GUIDE.txt`
* `S9 D PART 3 (HOMEWORK)MOD`: `README HOMEWORK ON PAIRS TRADING & V RATIO.docx`, `instructions_for_setting_up_ETF_name_DB.txt`, `RegressionSampleSize.docx`, `ReturnCalculationsForPairTrading.xlsx`, `detrendPrice.py`, `functions.py`, `WhiteRealityCheckFor1.py`, `ReversionNoLoopMod_DISTRIBUTED.ipynb`, `ReversionYesLoopMod_DISTRIBUTED.ipynb`
* `S9 G IntroductoryMaterialsPairsTrading`: `ANoteOnPairsTrading.txt`, `halfLife_burak_mod.py`, `PCA.py`, `Crypto Pairs trading_mod_simple_spread.ipynb`, `Crypto Pairs trading_mod_complex_spread.ipynb`, `Pairs_Trading_with_Machine_Learning_1_KAGGLE_VERSION_RUNTHIS.ipynb`
* *(Excluded per request: `S9 E MISCELLANEOUS (BONUSE)`)*

> **Notation Standard:** In strict accordance with the quantitative standard of this workspace, all mathematical expressions are rendered in clean, unambiguous plain-text notation (no raw LaTeX dollar formatting), ensuring seamless readability and export stability.

---

## 0. Executive Big Picture: The Statistical Arbitrage & Pairs Trading Pipeline

In Session 5, we studied a mean-reversion **Regression Channel** applied to a single asset (buying at `-2 sigma`, shorting at `+2 sigma`). However, single-asset mean reversion leaves the portfolio exposed to broad market beta crashes and secular trend breaks. Session 9 resolves this vulnerability by introducing **Strategy #4: Pairs Trading (Two-Asset Statistical Arbitrage)** — constructing a market-neutral, mean-reverting spread portfolio by pairing two economically or statistically linked instruments (going long the relatively undervalued asset and short the relatively overvalued asset).

```mermaid
flowchart TD
    subgraph Universe["1. Universe Selection"]
        DB["SQLite ETF Database (PythonData.db)<br>Query by Asset Class / Niche / Focus"]
        ML["Alternative ML Discovery (S9 G)<br>PCA + DBSCAN Clustering"]
    end

    subgraph Screen["2. Exhaustive Backtest Screening"]
        Loop["ReversionYesLoopMod_DISTRIBUTED<br>Trade all C(N,2) pairs in both directions<br>(yfirst & xfirst)"]
        Filter["Filter: Sharpe Ratio > 0.50<br>Visual Inspection: Smooth, Constant Profit"]
        DB --> Loop --> Filter
        ML --> Loop
    end

    subgraph Engine["3. Spread & Channel Modeling"]
        Spread["Spread Definition (ReversionNoLoopMod)<br>residuals_model=0: ln(y) - ln(x)<br>residuals_model=1: ln(y) - beta_t * ln(x) (window_hr_reg=58)"]
        Channel["Rolling OLS Regression Channel (y_hat)<br>zScore = (spread - mean) / stdSpread<br>Entry: |zScore| > 1 | Exit: zScore crosses 0"]
        Filter --> Spread --> Channel
    end

    subgraph Validate["4. Statistical Validation & Window Tuning"]
        VR["Lo & MacKinlay V-Ratio Test<br>VR < 1, |z| >= 1.24..1.64, n >= 100*lag<br>Optimize lookback window (e.g. 7 -> 10)"]
        ADF["ADF Unit-Root Test (low power)<br>& Half-Life = -ln(2)/lambda (target <= 30d)"]
        Channel --> VR
        Channel --> ADF
    end

    subgraph Defense["5. Data-Mining & Market-Drift Defense"]
        Detrend["detrendPrice.py<br>Strip secular linear market drift"]
        WRC["WhiteRealityCheckFor1.py<br>5,000-rep zero-centered bootstrap<br>Accept if p-value < 0.10 (or <= 0.11)"]
        VR --> Detrend --> WRC
        ADF --> Detrend
    end
```

### Core Engineering Takeaway
A rising, smooth backtest equity curve is **necessary but never sufficient**. Real-world quantitative trading requires proving three separate things before allocating capital:
1. **Non-Randomness:** The spread is genuinely mean-reverting rather than a random walk (Lo & MacKinlay Variance Ratio Test).
2. **True Edge over Market Drift & Luck:** Profits survive after detrending the underlying assets and pass bootstrap hypothesis testing (White's Reality Check).
3. **Portfolio Diversification & Risk Control:** Trading a single pair (e.g., `IYW/GOOGL` with Sharpe `0.84`) produces an uncomfortably volatile equity curve; robustness requires trading a diversified basket of validated pairs with disciplined short lookbacks.

---

## 1. Why Market Non-Randomness Matters (Part 1, Discussion 1: SL1–SL7)

If capital markets strictly obeyed a pure Random Walk or strong-form Efficient Market Hypothesis (EMH), future price changes would be completely independent of historical paths, making systematic arbitrage impossible. Quantitative traders study market anomalies precisely because **markets exhibit exploitable departures from randomness** (short-term mean reversion and intermediate-term momentum).

### Two Canonical Statistical Arbitrage Case Studies (Part 1 SL5–SL6)
Both funds below generated peak annual returns up to roughly **40% per year** using the same fundamental statistical arbitrage principle — betting that temporarily diverged price relationships will revert — yet differed fatally in risk architecture:

```
+---------------------------------------------------------------------------------------------------+
|                   STATISTICAL ARBITRAGE ARCHETYPES: LTCM vs. RENAISSANCE MEDALLION                |
+---------------------------+-----------------------------------+-----------------------------------+
| Dimension                 | LTCM (Infamous Case)              | Renaissance / Medallion (Famous)  |
+---------------------------+-----------------------------------+-----------------------------------+
| Principals                | Black, Scholes, Merton, Meriwether| Jim Simons & Quantitative Team    |
| Trade Style               | Larger, bolder, slower convergence| Smaller, discrete, faster turnover|
| Leverage & Liquidity Risk | Extreme leverage on illiquid      | Strict position limits, rapid     |
|                           | spreads; wiped out when spreads   | holding periods, massive breadth  |
|                           | widened during 1998 crisis        | across thousands of signals       |
| Outcome                   | Catastrophic collapse (1998)      | Sustained multi-decade alpha      |
+---------------------------+-----------------------------------+-----------------------------------+
```

**Course Bridge (Part 1 SL7):** The Session 9 program applies these exact statistical arbitrage principles in a disciplined, liquid format — trading pairs of ETFs within sector/asset-class families (which eliminates single-stock idiosyncratic shocks and yields smoother equity curves than single stocks).

---

## 2. The Variance Ratio (V-Ratio) Test & Capital Market Non-Randomness (Part 1 Discussion 2: SL8–SL32 & Part 2 SL12–SL21)

Created by **Andrew Lo and Craig MacKinlay (1988)** (and detailed in Stephen J. Taylor's *Asset Price Dynamics, Volatility and Prediction*, 2005), the **Variance Ratio (V-Ratio) Test** exploits a fundamental scaling law of random walks.

### Mathematical Derivation (Part 2 SL13–SL18)

1. **Period Log Returns & Additivity:**
   Let `r'_t = ln(P_t / P_{t-1})` be the 1-period log return. Because log returns are additive over time, an `N`-period (or `lag`-period) log return `r^(N)_t = ln(P_t / P_{t-N})` equals the sum of `N` consecutive 1-period log returns:
   `r^(N)_t = r'_t + r'_{t-1} + ... + r'_{t-N+1}`
   *(Note: This is the exact same additivity property used to accumulate daily log returns into backtest equity curves.)*

2. **General Variance of an N-Period Log Return:**
   Expanding the variance of a sum yields:
   `Var(r^(N)) = N * Var(r') + 2 * Sum_{i < j} Cov(r'_i, r'_j)`
   For example, for `N = 2`:
   `Var(r''_t) = Var(r'_t + r'_{t-1}) = Var(r'_t) + Var(r'_{t-1}) + 2 * Cov(r'_t, r'_{t-1})`

3. **Under the Random Walk Hypothesis (RWH):**
   If prices follow a random walk, 1-period log returns `r'` are independently and identically distributed (i.i.d.). Every pairwise covariance term `Cov(r'_i, r'_j)` equals **zero**, so multi-period variance scales linearly with `N`:
   `Var(r^(N)) = N * Var(r')`

4. **The Variance Ratio Statistic:**
   `VR(N) = Var(r^(N)) / (N * Var(r'))`

### Interpreting the V-Ratio Statistic & Z-Score (`M` / `z*`)

```
+---------------------------------------------------------------------------------------------------+
|                          VARIANCE RATIO (VR) REGIME INTERPRETATION MATRIX                         |
+------------------+-----------------------------------+--------------------------------------------+
| VR(N) Value      | Underlying Return Autocorrelation | Trading & Market Regime Implication        |
+------------------+-----------------------------------+--------------------------------------------+
| VR(N) = 1        | Zero autocorrelation (Cov = 0)    | Random Walk Hypothesis holds; unpredictable|
| VR(N) < 1        | Negative serial correlation       | MEAN REVERTING ("Fragile Trend") ->        |
|                  | (Cov < 0; reversals dampen var)   | Ideal for Pairs Trading / Reg Channel      |
| VR(N) > 1        | Positive serial correlation       | TRENDING / PERSISTENT ("Strong Trend") ->  |
|                  | (Cov > 0; trends amplify var)     | Ideal for Momentum (what rose N days ago   |
|                  |                                   | tends to keep rising)                      |
+------------------+-----------------------------------+--------------------------------------------+
```

* **Standardized Test Statistic (`zscore` or `M`):**
  Under the null hypothesis (RWH holds), the standardized V-Ratio statistic follows an approximate standard normal distribution `Normal(0, 1)`:
  `zscore = (VR(lag) - 1) / sqrt(varvrt)`
  * **Homoskedastic variance (`cor='hom'` in `functions.py`):**
    `varvrt = 2 * (2*lag - 1) * (lag - 1) / (3 * lag * n)`
  * **Heteroskedastic-robust variance (`cor='het'` in `functions.py`):**
    Weights lagged squared return cross-products `delta_j` by `(2 * (lag - j) / lag)^2` so volatility clustering does not create false rejections of the random walk.
* **Statistical Significance Thresholds (Part 2 SL20 & Part 1 SL32):**
  * **1-tailed test thresholds (`|zscore|`):**
    * `95%` confidence (`p <= 0.05`): `|zscore| >= 1.64`
    * `90%` confidence (`p <= 0.10`): `|zscore| >= 1.24`
    * `85%` confidence (`p <= 0.15`): `|zscore| >= 1.04`
  * **2-tailed 95% threshold (Part 1 SL32):** `|M| > 1.96`
* **Mandatory Sample Size Rule (Part 2 SL19–SL20):**
  The length `n` of the input series must be at least **100 times the lag / holding period**:
  `n / lag >= 100`  (i.e., `length >= 100 * lag`, e.g., `lag = 7` requires `n >= 700`; `lag = 5` requires `n >= 500`).
* **Implementation Caveat in `functions.py` (`vratio`):**
  In `functions.py`, `pval = normcdf(zscore)` evaluates the left-tail normal CDF:
  * When `VR < 1` (`zscore < 0`, mean reversion), `pval` is small — you want `pval <= 0.10` (or `<= 0.15`).
  * When `VR > 1` (`zscore > 0`, trend persistence), `normcdf(zscore)` returns the upper cumulative probability — you want `pval >= 0.90` (corresponding to `1 - p <= 0.10`).

### Empirical Evidence Against the Random Walk Hypothesis (Part 1 SL20–SL29)
* **Stuart Reid (2016, *TuringFinance*):** Tested 50 international stock market indices against Brownian Motion simulations with matched drift and volatility. **22 out of 50 indices** were statistically non-random, including:
  * SATRIX Financials Index (South Africa), Jakarta Composite Index (Indonesia), INMEX Index (Mexico), Colombo All Share Index (Sri Lanka), RTS Index (Russia), Nifty Fifty Index (India), Straits Times Index (Singapore), NYSE Arca Mexico Index, BEL 20 Index (Belgium), BSE 30 Sensitivity Index (India), and the Dow Jones Industrial Average.
* **S&P 500 Constituents (10-Year Daily Data, 484 Stocks, Holding Period = 2):**
  * **142 of 484 stocks (30%)** had statistically significant `z*`-scores at the **95% confidence level**.
  * **88 of 484 stocks (18%)** had statistically significant `z*`-scores at the **99% confidence level**.

---

## 3. Rules Testing & White's Reality Check (Part 1 Discussions 3–5: SL33–SL100)

Even after verifying that a market or spread is non-random, visual inspection of a smooth, upward-sloping equity curve is **subjective and dangerous**: an uptrending historical market can make a mediocre or randomly data-mined strategy appear profitable.

### Three Formal Rule-Validation Tests Compared (Part 1 SL39–SL44)

```
+---------------------------------------------------------------------------------------------------+
|                        HYPOTHESIS TESTS FOR TRADING SYSTEM VALIDATION                             |
+---------------------------+-----------------------------------+-----------------------------------+
| Test Name                 | What It Evaluates                 | Strength / Limitation             |
+---------------------------+-----------------------------------+-----------------------------------+
| 1. Pesaran-Timmermann     | Directional accuracy only         | Limitation: Can pass even if the  |
|    Test                   | (Up vs. Down frequency)           | strategy gets many tiny moves right|
|                           |                                   | while missing the 2-3 huge moves  |
|                           |                                   | that drive annual P&L.            |
+---------------------------+-----------------------------------+-----------------------------------+
| 2. Anatolyev-Gerko        | Both direction AND magnitude      | Captures cumulative return impact |
|    Test                   | of market moves                   | (must catch big moves consistently)|
+---------------------------+-----------------------------------+-----------------------------------+
| 3. White's Reality Check  | Whether strategy returns are      | COURSE PREFERRED: Isolates true   |
|    (WRC)                  | "atypically great" vs. zero-mean  | skill from both market uptrend    |
|                           | null via bootstrapping            | AND multi-rule data-mining bias.  |
+---------------------------+-----------------------------------+-----------------------------------+
```

### The Bootstrapping Theorem (Part 1 SL48–SL50)
> *"Sampling with replacement behaves on the original sample the way the original sample behaves on a population."* (The empirical distribution converges uniformly to the true distribution exponentially fast.)

**Critical Theorem Requirement:** Every bootstrapped resample must contain **exactly `N` observations**, equal to the length `N` of the original sample (e.g., `N = 1,231` daily returns).

### Crucial Distinction: Detrending vs. Zero-Centering (Part 1 SL55–SL57 & `detrendPrice.py`)
Students frequently confuse these two adjustments, which occur at **different stages** of the pipeline:
1. **Detrending (Asset / Market Price Level — Before Backtesting):**
   * Removes the secular linear market trend from the asset prices so a buy-biased or uptrending market cannot give a strategy "free" drift.
   * In `detrendPrice.py`: fits OLS `y = a + b*t` over the series, computes residuals `resid = y - y_hat`, and shifts upward by `abs(resid.min() + 0.1 * resid.min())` so detrended prices remain strictly positive (allowing `log()` transformations).
2. **Zero-Centering (Strategy Daily Return Level — Inside Bootstrap):**
   * Even on detrended prices, a rule might earn a non-zero mean daily return `ave`.
   * Under the null hypothesis `H0: E[r_rule] <= 0`, we subtract `ave` from every daily return (`centered_arr = arr - ave`) so the resampling "bucket" has an exact mean of `0.0`.

### Procedure A: White's Reality Check for a Single Rule (Part 1 SL51–SL74 & `WhiteRealityCheckFor1.py`, Aronson Ch. 5)
1. Compute the strategy's observed mean daily log return `ave` on detrended prices (`ser = np.log(ser + 1)`).
2. **Zero-center:** Subtract `ave` from each daily observation (`centered_arr = arr - ave`).
3. Place the `N` zero-centered returns into a sampling bucket.
4. Draw `N` observations **with replacement** (a day's return may appear multiple times or zero times) to form one pseudo-history of length `N`.
5. Compute the mean return of that resample.
6. Repeat Steps 4–5 **`reps = 5,000` times** (`WhiteRealityCheckFor1.py` sets `reps = 5000`, up to `50,000` if RAM permits) to build the null sampling distribution of the mean.
7. **Compute `p-value`:** The fraction of the 5,000 zero-centered bootstrap means that **exceed** the observed strategy mean `ave`.
8. **Decision Rule:**
   * Formal 95% threshold: `p < 0.05` (`ave > 95th percentile` of null means).
   * Course practical threshold (Part 2 SL11 & Homework README): **`p < 0.10`** (or `<= 0.11`) -> Reject `H0` and conclude the returns were NOT generated by chance.

### Procedure B: White's Reality Check for Multiple Rules — Defeating Data-Mining Bias (Part 1 SL75–SL100, Halbert White / Aronson Ch. 6 & Ch. 9)
If you test `N` rules (e.g., Aronson Ch. 9 tested over `6,000` S&P 500 rules, or our loop tests hundreds of ETF pairs) and pick only the highest-Sharpe winner, single-rule bootstrapping **understates the `p-value`** because the maximum of `N` zero-mean random variables has a positive expected value!

Halbert White's patented extension (using a simplified `N = 2` rules, 10-day example where `R1` has mean `1%` and `R2` has mean `2%`):
1. Number slips `1` through `T` (`1..10`) representing the trading **dates**, and place them in a bucket.
2. Sample `T` dates **with replacement** (e.g., `5, 3, 5, 5, 7, 2, 5, 8, 1, 2`). Resampling *dates* simultaneously across all rules preserves real cross-rule correlations.
3. Zero-center **each rule individually** by subtracting its own historical mean (`-1%` from `R1`, `-2%` from `R2`).
4. Construct pseudo-track records for **every rule** (`R1, R2, ..., RN`) using the sampled dates and their zero-centered returns, and compute each rule's resample mean.
5. **Take the MAXIMUM mean across all `N` rules** for that iteration (`max(mean_R1, mean_R2, ..., mean_RN)`) and store it.
6. Repeat Steps 2–5 `500` to `5,000` times to build the sampling distribution of the **maximum mean return across `N` zero-expectation rules**.
7. **`p-value`:** Fraction of those simulated maximums exceeding the observed best rule's mean (`2%`).

---

## 4. Statistical Arbitrage, Regression Channel Review & Pairs Trading Rationale (Part 1 Discussions 6–8: SL101–SL194 & `S9 G`)

### Single-Asset Regression Channel Recap (Part 1 SL101–SL127 & Part 2 SL2)
* **Assumption 1 (Log-Normality & Chebyshev / Empirical Rule):** Stock prices are lognormally distributed, so `ln(Price)` is approximately Normal: ~68% of observations lie within `+/- 1 sigma` of the mean and ~95% lie within `+/- 2 sigma`. Prices straying outside the 95% band (only 5% of the time) tend to bounce back toward the center.
* **Assumption 2 (Local Stationarity):** Rolling mean and standard deviation do not drift explosively over the trading horizon.
* **Multi-Timeframe Confluence (Part 1 SL120–SL126):** Institutional setups align four quadrants simultaneously — `1Y Weekly`, `3M Daily`, `90D Hourly`, `10D 15-Min`. For instance, an inverse hedge ETF (`SDS`) hitting `+2 sigma` across all frames signals exhaustion, whereas `LMT` hugging the mean in higher frames implies muted drift rather than a sharp reversal.

### Pairs Trading Core Mechanics (`IYW` vs `GOOGL` Walkthrough, Part 1 SL128–SL151 & Part 2 SL3)
**Pairs trading** simultaneously buys (longs) one asset and shorts a closely related asset whenever their historical spread diverges, betting on convergence back to equilibrium.
* **Why `IYW` vs. `GOOGL`?** Both belong to U.S. technology, and `GOOGL` is directly a **4.08%** constituent of the `IYW` ETF.
* **Classic Pairs Examples:** `KO` / `PEP` (Coca-Cola vs Pepsi), `WMT` / `TGT` (Walmart vs Target), `GM` / `F` (General Motors vs Ford), non-obvious statistical pair `C` / `HOG` (Citibank vs Harley-Davidson), and currency ETF pairs (`BZF/CEU`, `EUFX/EUO`, `DRR/FXSG`, `EUFX/UUP`, `FXA/URR`, `FXS/URR`, `FXF/CNY`).

**Numeric Example & Exact Terminology (Part 2 SL3):**
Suppose the historical long-term spread `IYW - GOOGL` averages **USD 3**, and currently widens to **USD 10** (`IYW = USD 20`, `GOOGL = USD 10`):
* Because `10 > 3`, the spread is **momentarily too expensive** -> we **SHORT the spread**:
  * **Short `IYW` at USD 20** and **Long `GOOGL` at USD 10**.
* When the spread converges back to **USD 3** (`IYW` falls to `USD 17`, `GOOGL` rises to `USD 14`), we neutralize both legs:
  * Buy back `IYW` at `17` -> profit `+USD 3`.
  * Sell `GOOGL` at `14` -> profit `+USD 4`.
  * **Total Profit = USD 7** (`= 10 - 3`, the exact contraction of the spread!).
* Conversely, if the spread falls to **USD 1** (below `3`, momentarily **too cheap**), we **LONG the spread** (Long `IYW`, Short `GOOGL`).

### Why Log-Price Difference `ln(A) - ln(B)` Instead of Raw Price Difference `A - B`? (Part 1 SL167)
* Raw stock prices are bounded below by zero and skewed (lognormal); subtracting `A - B` introduces severe non-normality if prices approach zero or diverge in scale.
* Taking natural logarithms makes each series approximately Normal: `ln(A)` is Normal and `ln(B)` is Normal.
* Because **the difference of two Normal random variables is also Normal**, the spread `ln(A) - ln(B) = ln(A / B)` oscillates symmetrically and predictably inside a Regression Channel.

### Correlation vs. Cointegration & Hedge Ratios (`ANoteOnPairsTrading.txt` & Part 1 SL173)
* **Correlation** measures short-term co-movement of *returns*, not whether *price levels* stay bound together over time (two trending series can have 0.99 return correlation yet drift infinitely far apart in price).
* **Cointegration (Intuitive Definition):** Assets `A` and `B` are cointegrated if their correlation is high AND there exists a constant/hedge ratio `K` (or `beta`) such that the linear combination `P(A) - K * P(B)` is stationary (mean-reverting around a constant mean).
* **Two-Step Mean-Reverting Portfolio Construction (`ANoteOnPairsTrading.txt`):**
  * **2 Assets:**
    1. Test cointegration via Engle-Granger (`statsmodels.tsa.stattools.coint()`).
    2. Regress `y` on `x` to obtain the **hedge ratio** `beta` (regression slope). In the simplest model, assume `beta = 1`.
  * **N Assets:** Use Johansen's test (`statsmodels.tsa.vector_ar.vecm.coint_johansen()`), which determines cointegration rank and multi-asset hedge weights simultaneously.

### Two Systematic Pair-Discovery Workflows (Part 1 SL176, Part 2 SL26 & `S9 G`)
1. **Approach 1 — Brute-Force Backtest First, Statistics Second (Course Primary Method):**
   Exhaustively backtest every `C(N, 2)` pair inside an ETF family (`ReversionYesLoopMod`), retain pairs with `Sharpe > 0.50` and smooth, steady equity curves, then run V-Ratio, ADF, Half-Life, and White's Reality Check.
2. **Approach 2 — Statistics / Machine Learning First, Backtest Second (`S9 G`):**
   In large universes (e.g., thousands of cryptocurrencies or `Q1500US` stocks), `N*(N-1)/2` brute force is computationally prohibitive. `Pairs_Trading_with_Machine_Learning_1_KAGGLE_VERSION_RUNTHIS.ipynb` demonstrates an unsupervised ML pipeline:
   * Run **PCA** on standardized asset returns (`PCA.py`) to extract latent risk factor loadings (`pca.components_.T`).
   * Concatenate PCA loadings with fundamental/microstructure features (`volume_MA`, `market_MA`, `close_ratio_MA`, `spread_MA`), standardize via `StandardScaler`, and apply **DBSCAN** density clustering (e.g. `eps=0.2, min_samples=3`; visualized via **t-SNE**).
   * Search for cointegrated pairs (`coint(S1, S2)`, `p < 0.05`) **only within each cluster**, slashing pair evaluations dramatically.

---

## 5. Deep-Dive Program Architecture: `ReversionNoLoopMod` & `ReversionYesLoopMod` (Part 2 SL1–SL33)

### Core Parameters & Design Switches (`ReversionNoLoopMod_DISTRIBUTED.ipynb` Cell 4 & Cell 7)

```
+---------------------------------------------------------------------------------------------------+
|                       PAIRS TRADING ENGINE CONTROL PARAMETERS (ReversionNoLoopMod)                |
+------------------+----------+---------------------------------------------------------------------+
| Parameter        | Default  | Behavior & Quantitative Rationale                                   |
+------------------+----------+---------------------------------------------------------------------+
| entryZscore      | 1        | Enter Short Spread when zScore > +1; Long Spread when zScore < -1.  |
|                  |          | (Note: Setting entryZscore = -1 flips strategy into momentum mode.) |
| exitZscore       | 0        | Neutralize/exit position when zScore crosses 0 (long-term mean).    |
| window           | 7        | Rolling lookback for spread channel mean (y_hat) & stdSpread.       |
|                  |          | Tuned via V-Ratio lag (e.g. 7 -> 10 lifts IYW/GOOGL Sharpe .80->.84)|
| regression       | 1        | 1 = Rolling OLS regression y_hat via Moore-Penrose pseudo-inverse   |
|                  |          |     pinv(X'X) X'y (recommended default); 0 = Simple rolling mean.   |
| residuals_model  | 0 or 1   | 0 = Simple log-price spread: spread = ln(y) - ln(x), beta = 1.      |
|                  |          | 1 = Cointegration spread: spread = ln(y) - beta_t * ln(x), using    |
|                  |          |     rolling OLS with window_hr_reg = 58 and constant = 0.           |
+------------------+----------+---------------------------------------------------------------------+
```

### Why `window_hr_reg = 58`? Green's (1991) Sample Size Rule (`RegressionSampleSize.docx`)
* Cited from VanVoorhis & Morgan (2007), Green (1991) provides two minimum sample-size rules of thumb for OLS regression with `k` predictors:
  1. **Testing overall model fit (`R^2` / adequacy of `y_hat`):** `N_min = 50 + 8 * k`.
     For univariate pairs regression (`k = 1` predictor `ln(x)`), `N_min = 50 + 8(1) = 58` -> exact basis for `window_hr_reg = 58`.
  2. **Testing individual predictor coefficients (`beta` significance):** `N_min = 104 + k`.
     For `k = 1`, `N_min = 105`.

### Two Complications When Using `residuals_model = 1` (Part 2 SL25 & SL29)
1. **Direction Asymmetry (`y ~ x` vs. `x ~ y`):**
   With `residuals_model = 0`, `ln(y) - ln(x)` is symmetric (switching `x` and `y` merely flips the sign of the spread and gives identical trades). With `residuals_model = 1`, regressing `y` on `x` yields a different hedge ratio and residual series than regressing `x` on `y`. Therefore, `ReversionYesLoopMod` executes **two loops** (`whichfirst = "yfirst"` and `"xfirst"`).
2. **Dynamic Share Allocation & Dollar-Neutral P&L Accounting (`ReturnCalculationsForPairTrading.xlsx`):**
   Every unit of spread requires holding `+1` unit of `y` and `-rolling_hedge_ratio` units of `x`.

### Exact Dollar Capital Allocation & P&L Accounting Chain (Cell 7 & `ReturnCalculationsForPairTrading.xlsx`)
Let `numUnits` be `+1` (Long spread), `-1` (Short spread), or `0` (Flat), forward-filled (`pad`) between entry and exit triggers:
1. **Dollar Capital Allocation in Each ETF:**
   * `positions_x = -1 * rolling_hedge_ratio * x * numUnits`
   * `positions_y = y * numUnits`
2. **Daily Dollar P&L (Strictly Lagged `t-1` Holdings to Prevent Look-Ahead Bias):**
   * `pnl_x = (x_t - x_{t-1}) * positions_x_{t-1} / x_{t-1}`
   * `pnl_y = (y_t - y_{t-1}) * positions_y_{t-1} / y_{t-1}`
   * `pnl = pnl_x + pnl_y`
3. **Gross Market Value (Total Deployed Capital Denominator):**
   * `portfolio_cost (GMV) = |positions_x| + |positions_y|`
4. **Daily Portfolio Return & Compounded Equity Curve:**
   * `port_rets = pnl / portfolio_cost_{t-1}`
   * `I_t = cumprod(1 + port_rets)`
   * Annualized Sharpe uses `trading_periods = 254`: `Sharpe = mean(port_rets) / std(port_rets) * sqrt(254)`.

### SQLite ETF Database & Exhaustive Loop (`ReversionYesLoopMod_DISTRIBUTED.ipynb`, Part 2 SL26–SL33)
* **Database Setup (`instructions_for_setting_up_ETF_name_DB.txt`):**
  * Place `PythonData.db` in `C:\sqlite\PythonData.db` (in Python on Windows, escape backslashes as `'C:\\sqlite\\PythonData.db'`; use `/` on Mac/Linux).
  * Inspect schema using **DB Browser for SQLite**: contains `etftable` and identical backup `etftable2`, with columns `FundName`, `Ticker`, `Asset Class`, `Strategy`, `Niche`, `Focus`, etc.
* **SQL Query & Pair Generation:**
  * Example query: `sql = 'SELECT Ticker FROM etftable WHERE "Asset Class" = "Currency";'` (or `"Niche" = "Energy"`, `"Focus" = "Silver"`, `"Focus" = "Copper"`).
  * `pd.read_sql(sql, conn)` pulls matching ETF tickers; `itertools.combinations(tickers, 2)` generates all `N*(N-1)/2` unique pairs.
  * `backtest(symbList, whichfirst)` saves equity curve PNGs (`Results/<Y>.<X>.png`) only when `Sharpe > 0.50`.
* **ETF-vs-ETF vs. ETF-vs-Constituent Stock (Part 2 SL33):**
  `PythonData.db` contains **ETFs only**, not individual constituent stocks. To pair an ETF against its own holdings (like `IYW` vs `GOOGL`), manually retrieve member tickers (e.g. from the iShares website), append the ETF ticker, and pass the list directly. However, **ETF-vs-ETF pairs generally yield less volatile equity curves** than ETF-vs-stock pairs.

---

## 6. Comparing the Three Mean-Reversion Statistical Tests (Part 2 SL20–SL24 & `S9 G`)

At the bottom of `ReversionNoLoopMod_DISTRIBUTED.ipynb`, three statistical tests are provided to validate mean reversion and tune the lookback `window`:

```
+---------------------------------------------------------------------------------------------------+
|                   COMPARISON OF MEAN-REVERSION TESTS (IYW vs. GOOGL CASE STUDY)                   |
+-------------------+---------------------------+---------------------------+-----------------------+
| Feature           | 1. Variance Ratio Test    | 2. Augmented Dickey-Fuller| 3. Half-Life Test     |
|                   |    (ff.vratio)            |    (ts.adfuller)          |    (Ornstein-Uhlenbeck|
+-------------------+---------------------------+---------------------------+-----------------------+
| Null Hypothesis   | Spread is a Random Walk   | Spread has a Unit Root    | Fits AR(1) / OU speed |
| / Mechanism       | (VR = 1)                  | (Random walk, non-stat.)  | deltaY = lambda*Y_t-1 |
| Key Formula /     | VR(q) = Var(r_q)/(q*Var_1)| t-stat on lagged level    | Half-Life =           |
| Criterion         | Want VR < 1, |z| >= 1.24  | Must be MORE NEGATIVE     | -ln(2) / lambda       |
|                   | (90%) or >= 1.64 (95%),   | than critical value       | Target: <= 30 days    |
|                   | p-val <= 0.10             | (-2.56 at 90% confidence) | (2*HL ~ full revert)  |
| Minimum Length    | length >= 100 * lag       | Needs ~3x length for power| Matches spread sample |
| IYW/GOOGL Result  | lag=7: |z|=1.45 (92%,p=7%)| len=700: stat = -1.89     | Half-life = 57 days   |
| (Part 2 SL20-24)  | lag=10: |z|=1.53 (94%)    | (inconclusive > -2.56).   | (too high vs <= 30).  |
|                   | Window 7->10 raises       | len=2100 (3x): -2.72      | Window=60 works, but  |
|                   | Sharpe 0.80 -> 0.84       | (passes, but stale data!) | worse than window=10! |
| Course Verdict    | BEST OVERALL: Higher power| LOW STATISTICAL POWER:    | Useful window proxy,  |
|                   | on recent data & directly | Often fails to reject RWH; | but long windows add  |
|                   | optimizes short window.   | forcing 3x older data     | dangerous short-leg   |
|                   |                           | hurts regime relevance.   | divergence exposure.  |
+-------------------+---------------------------+---------------------------+-----------------------+
```

* **ADF `regression` Parameter Rule (Part 2 SL22):** Inspect the spread plot first. Use `regression='c'` (constant) if a linear trend/non-zero drift is visible; otherwise use `regression='nc'` (no constant, no trend).
* **Why Keep Lookback Windows Short (Part 2 SL24):** Because pairs trading actively **shorts** one leg (`IYW` or `GOOGL`), holding positions over a 60-day window exposes the book to prolonged fundamental divergence and short-squeeze risk. Optimizing a short window (e.g., `10` days via V-Ratio lag maximization of `|z|`) responds faster to current volatility regimes.

---

## 7. Real-Market Constraints, Engineering Pitfalls & Code Audit Notes

1. **Structural Breaks & Divergence Risk (Part 1 SL150):**
   Even historically tight pairs (`KO/PEP`, `WMT/TGT`) have **no law forcing convergence**. M&A announcements, accounting scandals, or secular business shifts can push a spread out of sync for months or permanently. Mitigations:
   * Always anchor entries/exits to an objective Regression Channel (`zScore`).
   * Enforce strict stop-losses and position sizing.
   * **Trade a portfolio of many uncorrelated pairs simultaneously** rather than relying on a single pair.
2. **Single-Rule vs. Multiple-Rule Reality Check Trap:**
   `WhiteRealityCheckFor1.py` tests a *single* rule's detrended return series. When you scan `C(N, 2)` pairs in `ReversionYesLoopMod` and cherry-pick the top equity curve, there is residual data-mining bias unless tested out-of-sample or evaluated with multi-rule WRC.
3. **Starter Code Audit — Subtle Bugs & Quirks in Distributed Files:**
   * **Detrended `y` Bug in `ReversionNoLoopMod_DISTRIBUTED.ipynb` (Cell 7):**
     Line: `df1["price_change_y_DETREND"] = df1["y"] - df1["y"].shift(1)` accidentally references raw `df1["y"]` instead of `df1["y_DETREND"]` (while `x` uses `x_DETREND`). Correct this to `df1["y_DETREND"] - df1["y_DETREND"].shift(1)` so `port_rets_DETREND` fed into White's Reality Check is truly detrended on both legs.
   * **`half_life(ts)` Sign & Indexing Difference (`functions.py` vs. `halfLife_burak_mod.py`):**
     `halfLife_burak_mod.py` implements the standard Ornstein-Uhlenbeck form (`ylag = shift(1)`, `deltaY = in - ylag`, `halflife = -np.log(2)/lam`), whereas `functions.py` `half_life()` aligns `delta_ts = diff(ts)` against `ts[1:]` and returns `+log(2)/beta[0]`. Verify sign conventions when interpreting output.
   * **Plotting Order:** Calling `plt.show()` before `plt.savefig()` clears the matplotlib canvas and writes a blank PNG (explicitly noted in Cell 7 comments); call `savefig()` before `show()`.
   * **`yfinance` Reliability:** Always cache downloaded prices to `.csv` with `time.sleep(2)` throttling and verify single-level column shapes when running modern `yfinance` versions.

---

## 8. Session 9 Exercises, Homework Roadmap & Active Recall Flashcards

### Session 9 Exercises (`S.9 A README FIRST (MOD).docx`)
* **Requirement:** Summarize in a few lines each of the **first 5 Discussions (SL1–SL100)** of `PART 1 PRESENTATION (RATIONALE).pptx` (no exercises for Part 2):
  1. **Discussion 1 (SL1–SL7):** Why market non-randomness creates statistical arbitrage (LTCM vs. Medallion Fund).
  2. **Discussion 2 (SL8–SL32):** Lo & MacKinlay V-Ratio test (`VR < 1` mean-reverting, `VR > 1` trending) and empirical evidence rejecting random walks in global indices & S&P 500 stocks.
  3. **Discussion 3 (SL33–SL44):** Objective rule testing comparing Pesaran-Timmermann (direction), Anatolyev-Gerko (direction + magnitude), and White's Reality Check (atypical performance vs. chance).
  4. **Discussion 4 (SL45–SL74):** Single-rule WRC using the Bootstrapping Theorem, detrended prices, zero-centered returns, and 5,000 resamples of length `N`.
  5. **Discussion 5 (SL75–SL100):** Multi-rule WRC eliminating data-mining bias by resampling trading dates across all `N` rules simultaneously and building the distribution of the *maximum* zero-centered mean return.

### Homework 9 Quick-Reference Roadmap (`README HOMEWORK ON PAIRS TRADING & V RATIO.docx`)
* **Part (I) Required — ETF Pairs Discovery & Validation (1-Page Report):**
  1. Browse `C:\sqlite\PythonData.db` (`etftable`) in DB Browser for SQLite; select **3 to 6 ETF families** (e.g. `Asset Class = "Currency"`, `Niche = "Energy"`, `Focus = "Silver"`).
  2. Run `ReversionYesLoopMod_DISTRIBUTED` on each family; select the **3 best pairs (1 per family)** with `Sharpe > 0.50` and smooth, consistent equity curves.
  3. Run those 3 pairs in `ReversionNoLoopMod_DISTRIBUTED` to obtain full metrics (Annual Return, CAGR, Sharpe), **White's Reality Check `p-value`** (target `< 0.10`), plus **V-Ratio, ADF, and Half-Life**, and optimize `window` via V-Ratio lag.
* **Part (II) Optional / Strongly Recommended — Global Index V-Ratio Study (1-Page Report):**
  * Run `functions.vratio` (varying `lag` from `2` to `3, 4, 5`) on `SPY`, `QQQ`, `IWM` plus ETFs tracking the 11 international indices (e.g., South Africa, Indonesia, Mexico, Sri Lanka, Russia, India, Singapore, Belgium, Dow Jones) to diagnose random walk (`VR ~ 1`), mean reversion (`VR < 1`), or persistence (`VR > 1`) with `pval <= 0.15`.

### High-Yield Active Recall Checklist
1. **Why does `VR(q) < 1` imply mean reversion?** Because negative autocorrelation between consecutive returns makes `Cov(r'_i, r'_j) < 0`, causing `Var(r_q)` to grow slower than `q * Var(r_1)`.
2. **What is the minimum data length for a V-Ratio test at `lag = 10`?** `100 * 10 = 1,000` observations (`n / lag >= 100`).
3. **How do detrending and zero-centering differ in WRC?** Detrending removes market drift from asset prices *before* running the strategy; zero-centering subtracts the strategy's own sample mean *after* running the strategy so the bootstrap bucket obeys `H0: E[r] = 0`.
4. **Why does multi-rule WRC take the `max` across all `N` rules in each bootstrap draw?** To model the distribution of the *best-looking* rule formed purely by data-mining luck when all `N` rules actually have zero true expected return.
5. **Why does `ReversionNoLoopMod` use `window_hr_reg = 58` for `residuals_model = 1`?** By Green's (1991) sample size rule `N >= 50 + 8k` for overall model fit (`R^2`), `k = 1` predictor gives `50 + 8(1) = 58`.
6. **Why does V-Ratio outperform ADF and Half-Life for tuning the pairs trading window?** ADF suffers from low statistical power (forcing 3x older stale data), and Half-Life often suggests long windows (e.g. 57 days) that expose short positions to divergence risk; V-Ratio identifies shorter, high-confidence mean-reversion lags (e.g. `10` days).
