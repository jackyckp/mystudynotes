# APS1051: Portfolio Management under Real Market Constraints
## Session 9 深度研習筆記（廣東話版）

**課程代號：** APS1051: Portfolio Management under Real Market Constraints  
**本節主題：** **第四大核心策略 — 真實市場限制下嘅統計套利（Statistical Arbitrage）與配對交易（Pairs Trading）：市場非隨機性檢驗（Lo & MacKinlay 方差比檢驗 V-Ratio）、交易規則統計檢驗與防數據挖掘（White's Reality Check）、回歸通道雙資產引擎（`ReversionNoLoop` / `ReversionYesLoop`）、協整（Cointegration）、半衰期（Half-Life）、美元中性會計核算與機器學習聚類選對**

---

### 本筆記整合之原始教材清單
* `S9 B PRESENT`：`S.9 A README FIRST (MOD).docx`
* `S9 B PRESENT / Part 1`：`PART 1 PRESENTATION (RATIONALE).pptx`（共 194 頁投影片，涵蓋 Discussions 1–8）
* `S9 B PRESENT / Part 2`：`A HOW TO USE THE PROGRAM RegressionChannel2AssetTrading.pptx`（共 33 頁）、`B COMMENTS ON RegressionChannel2AssetTrading.pdf` / `RegressionChannel2AssetTrading_GUIDE.txt`
* `S9 D PART 3 (HOMEWORK)MOD`：`README HOMEWORK ON PAIRS TRADING & V RATIO.docx`、`instructions_for_setting_up_ETF_name_DB.txt`、`RegressionSampleSize.docx`、`ReturnCalculationsForPairTrading.xlsx`、`detrendPrice.py`、`functions.py`、`WhiteRealityCheckFor1.py`、`ReversionNoLoopMod_DISTRIBUTED.ipynb`、`ReversionYesLoopMod_DISTRIBUTED.ipynb`
* `S9 G IntroductoryMaterialsPairsTrading`：`ANoteOnPairsTrading.txt`、`halfLife_burak_mod.py`、`PCA.py`、`Crypto Pairs trading_mod_simple_spread.ipynb`、`Crypto Pairs trading_mod_complex_spread.ipynb`、`Pairs_Trading_with_Machine_Learning_1_KAGGLE_VERSION_RUNTHIS.ipynb`
* *（按要求略過：`S9 E MISCELLANEOUS (BONUSE)`）*

> **排版規範說明：** 本文件嚴格遵守工作區量化標準，所有數學公式與指標代號均採用清晰易讀嘅純文字符號（唔使用原始 LaTeX 錢號），保證跨平台閱讀同導出絕對穩定。

---

## 0. 一頁紙全景圖：統計套利與配對交易工程閉環

喺 Session 5，我哋學過將均值回歸嘅 **Regression Channel（回歸通道）** 應用喺單一資產（低於 `-2 sigma` 買入、高於 `+2 sigma` 沽空）。但單一資產策略有一個致命弱點：一旦大市出現結構性單邊大跌或者長週期趨勢突變，成個倉位就會暴露喺市場系統性風險（Market Beta）之下。Session 9 正式引入 **第四大交易策略：配對交易（Pairs Trading / Two-Asset Statistical Arbitrage）** —— 透過同時「買入被相對低估嘅資產 + 沽空被相對高估嘅資產」，構建一個**市場中性（Market-Neutral）、均值回歸（Mean-Reverting）**嘅價差投資組合。

```mermaid
flowchart TD
    subgraph Universe["1. 資產池篩選 (Universe Selection)"]
        DB["SQLite ETF 資料庫 (PythonData.db)<br>按 Asset Class / Niche / Focus 查詢"]
        ML["機器學習探索路徑 (S9 G)<br>PCA 降維 + DBSCAN 密度聚類"]
    end

    subgraph Screen["2. 窮舉回測海選 (Exhaustive Screening)"]
        Loop["ReversionYesLoopMod_DISTRIBUTED<br>雙向遍歷全部 C(N,2) 組合<br>(yfirst 與 xfirst 迴圈)"]
        Filter["初篩：Sharpe Ratio > 0.50<br>肉眼檢視：資金曲線平滑、盈利穩定"]
        DB --> Loop --> Filter
        ML --> Loop
    end

    subgraph Engine["3. 價差與回歸通道建模"]
        Spread["價差計算模式 (ReversionNoLoopMod)<br>residuals_model=0: ln(y) - ln(x)<br>residuals_model=1: ln(y) - beta_t * ln(x) (window_hr_reg=58)"]
        Channel["滾動線性回歸通道 (y_hat)<br>zScore = (spread - mean) / stdSpread<br>入場: |zScore| > 1 | 平倉: zScore 穿過 0"]
        Filter --> Spread --> Channel
    end

    subgraph Validate["4. 統計檢驗與視窗優化"]
        VR["Lo & MacKinlay V-Ratio 檢驗<br>VR < 1, |z| >= 1.24..1.64, n >= 100*lag<br>優化回看視窗 (例如 7 -> 10)"]
        ADF["ADF 單根檢驗 (檢驗效能較低)<br>& 半衰期 Half-Life = -ln(2)/lambda (目標 <= 30日)"]
        Channel --> VR
        Channel --> ADF
    end

    subgraph Defense["5. 防數據挖掘與大市順風車檢驗"]
        Detrend["detrendPrice.py<br>剔除標的長期線性升勢/趨勢"]
        WRC["WhiteRealityCheckFor1.py<br>5,000 次零均值拔靴抽樣 (Bootstrap)<br>p-value < 0.10 (或 <= 0.11) 先算過關"]
        VR --> Detrend --> WRC
        ADF --> Detrend
    end
```

### 實戰核心思維
喺真實市場落注之前，一條「靚仔」嘅回測資金曲線（Equity Curve）只係入場券，絕對唔夠作為落注依據。真正嘅量化經理必須證明三件事：
1. **價差唔係隨機漫步（Non-Randomness）：** 用 Lo & MacKinlay 方差比檢驗（V-Ratio）證明價差真係有均值回歸特性。
2. **真本事而非好彩或大市帶動：** 用 `detrendPrice` 抽走大市趨勢後，再用 White's Reality Check（WRC）證明策略回報唔係靠撞彩或者過度擬合（Data Mining）。
3. **分散多對交易（Portfolio of Pairs）：** 單靠一對組合（例如 `IYW/GOOGL` Sharpe 得 `0.84`）曲線依然太波動，一定要同時交易一籃子通過檢驗嘅配對先可以壓低組合波動率。

---

## 1. 點解市場「非隨機性」對我哋咁重要？（Part 1, Discussion 1: SL1–SL7）

如果金融市場完全符合「隨機漫步假說（Random Walk Hypothesis）」或者強式有效市場假說（EMH），咁未來價格變動就同歷史完全獨立，任何系統性套利策略都唔應該存在。正正因為市場存在人類行為偏差、流動性衝擊同機構再平衡效應，市場先會出現**非隨機性（Non-Randomness）**—— 即係短期過度偏離後嘅均值回歸，或者特定週期下嘅趨勢延續。

### 兩大統計套利傳奇案例對比（Part 1 SL5–SL6）
歷史上兩個最著名嘅對沖基金都係用同一個核心思想 —— **統計套利（Statistical Arbitrage）** —— 最高峰期同樣賺到接近 **每年 40% 回報**，但風險控制截然不同：

```
+---------------------------------------------------------------------------------------------------+
|                        統計套利兩大對立範式：LTCM 崩盤 vs. 文藝復興大獎章基金                        |
+---------------------------+-----------------------------------+-----------------------------------+
| 比較維度                  | LTCM（反面教材／惡名昭彰）         | Renaissance / Medallion（正面典範）|
+---------------------------+-----------------------------------+-----------------------------------+
| 核心人物                  | Black, Scholes, Merton, Meriwether| Jim Simons 及其量化研究團隊       |
| 操作節奏與規模            | 重注、進取、收斂速度慢（長週期）   | 細注、低調、高頻快速輪動          |
| 槓桿與流動性風險          | 極高槓桿押注非流動性價差；1998 危機| 嚴格控制單注風險、快進快出、用極高|
|                           | 期間價差唔單止唔收斂反而爆闊，清盤| 交易廣度分散風險                  |
| 最終結局                  | 1998 年慘烈爆倉，需聯儲局協調救市  | 數十年持續跑贏全球金融市場        |
+---------------------------+-----------------------------------+-----------------------------------+
```

**同本課程程式嘅聯繫（Part 1 SL7）：** 今堂提供嘅 Python 程式將同一套統計套利邏輯應用喺**同行業／同資產類別嘅 ETF 配對**之上 —— 因為 ETF 本身已經分散咗單隻股票暴雷風險，配對出嚟嘅資金曲線比個股配對更加平穩。

---

## 2. 方差比檢驗（V-Ratio Test）與資本市場非隨機性（Part 1 Discussion 2: SL8–SL32 & Part 2 SL12–SL21）

由 **Lo & MacKinlay (1988)** 提出（教材亦引用 Stephen J. Taylor 2005 年著作 *Asset Price Dynamics, Volatility and Prediction*），**方差比檢驗（Variance Ratio Test）** 利用隨機漫步喺方差時間尺度上嘅線性加法規律，精準識別一個時間序列係「隨機漫步」、「均值回歸」定「持續趨勢」。

### 數學推導直覺（Part 2 SL13–SL18）

1. **多期對數回報率（Period Log Returns）與可加性：**
   設 1 期對數回報為 `r'_t = ln(P_t / P_{t-1})`。由於對數回報率具有完美可加性，`N` 期（或 `lag` 期）對數回報 `r^(N)_t = ln(P_t / P_{t-N})` 等於連續 `N` 個 1 期對數回報之和：
   `r^(N)_t = r'_t + r'_{t-1} + ... + r'_{t-N+1}`
   *（提示：呢個亦係點解我哋寫程式計策略資金曲線時，可以直接將每日對數回報相加。）*

2. **多期對數回報嘅方差展開式：**
   以 `N = 2` 為例：
   `Var(r''_t) = Var(r'_t + r'_{t-1}) = Var(r'_t) + Var(r'_{t-1}) + 2 * Cov(r'_t, r'_{t-1})`
   推廣至任意 `N` 期：
   `Var(r^(N)) = N * Var(r') + 2 * Sum_{i < j} Cov(r'_i, r'_j)`

3. **喺隨機漫步假說（RWH）之下：**
   如果資產價格跟從隨機漫步，每日回報 `r'` 係獨立同分佈（i.i.d.）嘅隨機變數，所有唔同期數之間嘅協方差 `Cov(r'_i, r'_j)` 全數等於 **0**。於是多期方差必須精確等於單期方差嘅 `N` 倍：
   `Var(r^(N)) = N * Var(r')`

4. **方差比統計量（V-Ratio Statistic）：**
   `VR(N) = Var(r^(N)) / (N * Var(r'))`

### V-Ratio 數值與 Z-Score（`M` 或 `z*`）解讀指南

```
+---------------------------------------------------------------------------------------------------+
|                              方差比 (V-Ratio) 市場狀態診斷矩陣                                     |
+------------------+-----------------------------------+--------------------------------------------+
| VR(N) 數值       | 序列自相關性 (Autocorrelation)    | 市場行為同實戰交易策略啟示                 |
+------------------+-----------------------------------+--------------------------------------------+
| VR(N) = 1        | 零自相關（Cov = 0）               | 符合隨機漫步假說（Random Walk），無規律可尋|
| VR(N) < 1        | 負自相關（Cov < 0；反轉抵銷波動） | 均值回歸（Fragile Trend）-> 最適合配對交易 |
|                  |                                   | 同回歸通道低買高賣策略                     |
| VR(N) > 1        | 正自相關（Cov > 0；趨勢放大波動） | 趨勢延續（Strong Trend）-> 適合動量策略    |
|                  |                                   | （例如 N 日前升，今日傾向繼續升）          |
+------------------+-----------------------------------+--------------------------------------------+
```

* **標準化 Z 分數（`zscore` 或 `M`）：**
  喺隨機漫步假設成立時，樣本方差比經過標準化後近似服從標準正態分佈 `Normal(0, 1)`：
  `zscore = (VR(lag) - 1) / sqrt(varvrt)`
  * **同方差公式（`cor='hom'`，見 `functions.py`）：**
    `varvrt = 2 * (2*lag - 1) * (lag - 1) / (3 * lag * n)`
  * **異方差穩健公式（`cor='het'`，見 `functions.py`）：**
    利用加權係數 `(2 * (lag - j) / lag)^2` 修正波動率聚集（Volatility Clustering）帶來嘅誤差，避免將波幅變化誤判為非隨機性。
* **統計顯著性門檻（Part 2 SL20 & Part 1 SL32）：**
  * **單尾檢驗門檻（`|zscore|`）：**
    * `95%` 置信度（`p <= 0.05`）：`|zscore| >= 1.64`
    * `90%` 置信度（`p <= 0.10`）：`|zscore| >= 1.24`
    * `85%` 置信度（`p <= 0.15`）：`|zscore| >= 1.04`
  * **雙尾 95% 門檻（Part 1 SL32）：** `|M| > 1.96`
* **強制樣本數量要求（Part 2 SL19–SL20）：**
  輸入序列長度 `n` 至少要達到測試滯後期 `lag` 嘅 **100 倍**：
  `n / lag >= 100`（即係 `length >= 100 * lag`，例如測試 `lag = 7` 就最少要 `700` 個交易日數據；`lag = 5` 最少 `500` 日）。
* **`functions.py` 入面 `vratio()` 嘅 `pval` 陷阱：**
  程式入面寫咗 `pval = normcdf(zscore)`（左尾累積分佈函數）：
  * 當 `VR < 1`（`zscore < 0`，代表均值回歸），`pval` 會好細，你要搵 **`pval <= 0.10`**（或者 `<= 0.15`）。
  * 當 `VR > 1`（`zscore > 0`，代表趨勢延續），`normcdf(zscore)` 輸出嘅其實係右尾對應嘅「置信水平」，你要搵 **`pval >= 0.90`**（即係 `1 - p <= 0.10`）。

### 推翻隨機漫步假說嘅實證證據（Part 1 SL20–SL29）
* **Stuart Reid (2016, *TuringFinance*)：** 用同真實指數相同漂移率同波動率嘅模擬布朗運動做基準，測試全球 50 個主要市場指數。結果發現 **50 個入面有 22 個並唔係隨機漫步**，包括：南非 SATRIX 金融指數、印尼雅加達綜合指數、墨西哥 INMEX、斯里蘭卡科倫坡全股指數、俄羅斯 RTS、印度 Nifty 50、新加坡海峽時報指數、NYSE Arca 墨西哥指數、比利時 BEL 20、印度 BSE 30 Sensex，甚至連美國道瓊斯工業平均指數（DJIA）都唔係隨機漫步！
* **標普 500 成分股實證（過去 10 年日線數據，484 隻股票，持有期 = 2）：**
  * **142 隻（30%）** 喺 **95% 置信水平**下顯著非隨機。
  * **88 隻（18%）** 喺 **99% 置信水平**下顯著非隨機。

---

## 3. 交易規則統計檢驗與 White's Reality Check（Part 1 Discussions 3–5: SL33–SL100）

搵到非隨機嘅市場或者價差之後，如果我哋回測出一個回報高、波動低嘅資金曲線，點樣知道佢唔係純粹靠「大市升勢」或者「數據挖掘撞彩（Data Mining）」得返嚟？淨係靠肉眼睇圖（Visual Inspection）太主觀，必須引入嚴格假設檢驗。

### 三大規則檢驗方法對比（Part 1 SL39–SL44）

```
+---------------------------------------------------------------------------------------------------+
|                                  交易系統假設檢驗三大方法對比                                      |
+---------------------------+-----------------------------------+-----------------------------------+
| 檢驗名稱                  | 評估對象                          | 優點與核心限制                     |
+---------------------------+-----------------------------------+-----------------------------------+
| 1. Pesaran-Timmermann     | 淨係測試「預測方向」準唔準        | 致命弱點：就算全年錯失兩三次最大單|
|    Test                   | （升定跌嘅命中率）                | 日爆升／暴跌，只要細波動估中得多都|
|                           |                                   | 會當你「極成功」，忽略左幅度同盈利|
+---------------------------+-----------------------------------+-----------------------------------+
| 2. Anatolyev-Gerko        | 同時測試「方向」同埋「波幅大小」  | 更貼近累積回報表現（捕捉大波幅先至|
|    Test                   |                                   | 會高分）。                        |
+---------------------------+-----------------------------------+-----------------------------------+
| 3. White's Reality Check  | 測試策略係咪「異常優秀」          | 課程首選：透過拔靴法構造零預期回報|
|    (WRC)                  | （獨立於大市走勢同隨機撞彩）      | 基準分佈，同時對抗市場漂移同多重測|
|                           |                                   | 試數據挖掘偏差。                  |
+---------------------------+-----------------------------------+-----------------------------------+
```

### 拔靴法定理（The Bootstrapping Theorem，Part 1 SL48–SL50）
> *「對原始樣本進行有放回抽樣（Sampling with Replacement）所表現出嘅統計規律，等同於原始樣本相對整個母體所表現出嘅規律。」*（經驗分佈函數會以指數速度均勻收斂至真實分佈函數。）

**關鍵數學鐵律：** 每一次拔靴重抽樣本（Resample）嘅觀測值數量，必須**嚴格等於**原始樣本嘅長度 `N`（例如原始回測有 `N = 1,231` 個交易日，每次抽樣都要抽出 `1,231` 日）。

### 必考易錯區：去趨勢（Detrending）vs. 零中心化（Zero-Centering）（Part 1 SL55–SL57 & `detrendPrice.py`）
呢兩個步驟喺管線唔同階段執行，絕對唔可以撈亂：
1. **去趨勢（Detrending — 喺標的價格層面、回測之前做）：**
   * 目的係抽走資產本身嘅長期上升／下跌趨勢（平均每日變動變為零），令系統唔可以靠大市牛市「坐順風車」。
   * `detrendPrice.py` 做法：用 OLS 擬合 `y ~ a + b*t`，取出殘差 `resid = y - y_hat`，再統一加上 `abs(resid.min() + 0.1 * resid.min())` 確保去趨勢後嘅價格保持正數（方便計 `log()`）。
2. **零中心化（Zero-Centering — 喺策略回報層面、抽樣之前做）：**
   * 即使喺去趨勢數據上運行，策略依然可能賺到非零平均日回報 `ave`。
   * 為了符合虛無假設 `H0: E[r_rule] <= 0`（策略本身無任何優勢），必須將策略每一日嘅回報減去佢自己嘅樣本均值：`centered_arr = arr - ave`，先放入抽樣桶入面。

### 步驟 A：單一規則 White's Reality Check（Part 1 SL51–SL74 & `WhiteRealityCheckFor1.py`，Aronson 第 5 章）
1. 喺去趨勢價格下，計算策略每日對數回報（`np.log(ser + 1)`）同觀察均值 `ave`。
2. **零中心化：** `centered_arr = arr - ave`，確保桶入面數據平均值係 `0`。
3. 放入「抽樣桶」，進行**有放回隨機抽樣** `N` 次（同原樣本同長度），砌出一條新嘅偽歷史回報序列，計佢嘅平均值。
4. 重複上述重抽 **`reps = 5,000` 次**（`WhiteRealityCheckFor1.py` 預設 `5000`，記憶體夠可上調至 `50,000`），形成「零均值假設下平均回報嘅抽樣分佈」。
5. **計算 `p-value`：** 統計 5,000 個隨機均值入面，有幾多比例**大於**我哋策略真實觀察到嘅均值 `ave`。
6. **判斷標準：**
   * 嚴格 95% 標準：`p < 0.05`（`ave` 超過第 95 百分位數）。
   * 本課程實戰標準（Part 2 SL11 與 Homework README）：**`p < 0.10`**（或 `<= 0.11`），代表可以拒絕 `H0`，證明策略回報唔係撞彩。

### 步驟 B：多規則 White's Reality Check — 對抗數據挖掘偏差（Part 1 SL75–SL100，Halbert White / Aronson 第 6 及第 9 章）
如果你回測咗 `N` 條規則（例如 Aronson 第 9 章一次過測試 6,000 條標普規則，或者我哋用 Loop 掃描幾百對 ETF）然後只揀表現最好嗰一對，單規則 Bootstrap 會**嚴重低估 `p-value`** —— 因為就算 `N` 條規則真實期望值全部都係 `0`，`N` 個隨機變數入面「最大值（Max）」嘅期望值本身一定大過零！

Halbert White 專利修正法（課堂簡化例子：`N = 2` 條規則 `R1` 平均日賺 `1%`、`R2` 平均日賺 `2%`，共 10 日）：
1. 將 `1` 到 `T`（`1..10`）號日期寫喺紙條放入桶入面。
2. **有放回抽出 `T` 個日期**（例如抽中 `5, 3, 5, 5, 7, 2, 5, 8, 1, 2`）。同時對所有規則抽出相同日期序列，可以保留規則之間嘅真實橫截面相關性。
3. 將**每一條規則分別零中心化**（`R1` 每日減 `1%`，`R2` 每日減 `2%`）。
4. 根據抽出嘅日期，分別計算 `R1, R2, ..., RN` 喺呢 `T` 日嘅零中心化均值。
5. **只記錄所有 `N` 條規則均值入面嘅「最大值」** `max(mean_R1, mean_R2, ..., mean_RN)`。
6. 重複步驟 2–5 共 `500` 至 `5,000` 次，構建「零預期回報宇宙中最佳表現規則」嘅抽樣分佈。
7. **`p-value`：** 呢批模擬最大值入面，超過觀察最佳規則均值（`2%`）嘅比例。

---

## 4. 統計套利、回歸通道回顧與配對交易原理（Part 1 Discussions 6–8: SL101–SL194 & `S9 G`）

### 單資產回歸通道核心回顧（Part 1 SL101–SL127 & Part 2 SL2）
* **假設一（對數正態分佈與切比雪夫／經驗法則）：** 股票價格大致呈對數正態分佈，因此 `ln(Price)` 服從正態分佈：大約 68% 時間處於均值 `+/- 1 sigma` 內，約 95% 時間處於均值 `+/- 2 sigma` 內。當價格跌出 95% 通道外（只有 5% 機率），好大機會反彈回通道中心。
* **假設二（局部平穩性）：** 滾動均值同滾動標準差喺短期交易視窗內唔會出現劇烈突變。
* **多時間框架共振（Multi-Timeframe Confluence，Part 1 SL120–SL126）：** 同時睇四個視窗（`1年週線`、`3個月日線`、`90日小時線`、`10日15分鐘線`）。例如反向 ETF `SDS` 四個框架同時頂住上軌 `+2 sigma`，見頂回落信號極強；而 `LMT` 大框架貼近均值，就唔會急於逆勢沽空。

### 配對交易運作實例與專業術語（`IYW` vs `GOOGL`，Part 1 SL128–SL151 & Part 2 SL3）
**配對交易**即係同時買入一隻股、沽空另一隻高度相關／協整嘅股，賭佢哋短暫偏離之後會重回歷史同步關係：
* **經典案例：** `KO / PEP`（可口可樂 vs 百事）、`WMT / TGT`（沃爾瑪 vs Target）、`GM / F`（通用 vs 福特）、跨行業統計配對 `C / HOG`（花旗銀行 vs 哈雷電單車），以及 ETF 配對（例如外匯 ETF `BZF/CEU`, `EUFX/EUO`, `DRR/FXSG`, `EUFX/UUP`, `FXA/URR`, `FXS/URR`, `FXF/CNY`）。
* **點解揀 `IYW` vs. `GOOGL`？** 兩者都係美國科技板塊，而且 `GOOGL` 本身就係 `IYW` 科技 ETF 嘅成分股（權重佔 **4.08%**），長期走勢必然互相牽引。

**數字推演與術語（Part 2 SL3）：**
假設 `IYW - GOOGL` 歷史長期平均價差係 **USD 3**。而家見到 `IYW = USD 20`、`GOOGL = USD 10`，價差擴闊到 **USD 10**：
* 因為 `10 > 3`，代表價差暫時**太貴（Overpriced）** -> 我哋要 **Short the spread（沽空價差）**：
  * **沽空 `IYW`（賣出價 USD 20）** + **買入 `GOOGL`（買入價 USD 10）**。
* 等到價差收窄返去長期均值 **USD 3**（假設 `IYW` 跌到 `USD 17`，`GOOGL` 升到 `USD 14`），同時平倉：
  * 平空倉買回 `IYW` 賺 `+USD 3`；平多倉賣出 `GOOGL` 賺 `+USD 4`。
  * **總利潤 = USD 7**（啱啱好等於入場價差 `10` 減平倉價差 `3`！）。
* 相反，如果價差跌到 **USD 1**（太便宜），就應該 **Long the spread（買入價差）**：買入 `IYW` 同時沽空 `GOOGL`。

### 點解用對數價差 `ln(A) - ln(B)` 而唔係直接相減 `A - B`？（Part 1 SL167）
* 原始股價只能大於零、呈偏態（Lognormal），如果價格跌近零或者兩隻股價位差好遠，直接用 `A - B` 會嚴重偏離正態分佈。
* 取自然對數之後，`ln(A)` 同 `ln(B)` 各自近似正態分佈；而**兩個正態分佈隨機變數嘅差依然係正態分佈**。所以 `ln(A) - ln(B) = ln(A / B)` 會喺回歸通道內對稱、穩定地擺動。

### 相關性（Correlation）vs. 協整（Cointegration）與對沖比率（`ANoteOnPairsTrading.txt` & Part 1 SL173）
* **相關性只睇短期回報方向**（兩隻不斷單邊上升嘅股票可以有 0.99 相關性，但價格距離越拉越開）；**協整睇長期價格均衡**。
* **協整直覺定義：** 若 `A` 同 `B` 高度相關，而且存在常數／對沖比率 `K`（或 `beta`）令組合 `P(A) - K * P(B)` 足夠頻繁地穿過均值（即 `P(A)/P(B)` 呈均值回歸），兩者就係協整。
* **構建均值回歸組合兩部曲（`ANoteOnPairsTrading.txt`）：**
  * **2 隻資產：** (1) 用 Engle-Granger 檢驗 `statsmodels.tsa.stattools.coint()` 測協整；(2) 用 OLS 回歸求出斜率即**對沖比率（Hedge Ratio `beta`）**（最簡單版本直接設 `beta = 1`）。
  * **N 隻資產：** 用 Johansen 協整檢驗 `statsmodels.tsa.vector_ar.vecm.coint_johansen()` 一次過求出協整向量同對沖權重。

### 兩大系統化尋對策略（Part 1 SL176, Part 2 SL26 & `S9 G`）
1. **路線一（課程主力方法）：暴力回測先行，統計驗證殿後** —— 用 `ReversionYesLoopMod` 掃描成個板塊所有 `C(N, 2)` 組合，留低 `Sharpe > 0.50` 而且曲線平滑嘅配對，再用 WRC、V-Ratio、ADF、Half-Life 驗身。
2. **路線二（`S9 G` 機器學習路徑）：統計／聚類先行，回測殿後** —— 面對成千上萬隻股票或加密貨幣，窮舉 `N*(N-1)/2` 太慢。`Pairs_Trading_with_Machine_Learning_1_KAGGLE_VERSION_RUNTHIS.ipynb` 先用 **PCA** 抽取回報因子負荷，結合 `volume_MA`、`market_MA`、`close_ratio_MA`、`spread_MA` 標準化後做 **DBSCAN 密度聚類**（並用 **t-SNE** 視覺化），只喺同一聚類入面用 `coint()` 搵協整配對，大幅壓縮搜尋空間。

---

## 5. 程式架構深潛：`ReversionNoLoopMod` 與 `ReversionYesLoopMod`（Part 2 SL1–SL33）

### 核心參數控制面板（`ReversionNoLoopMod_DISTRIBUTED.ipynb` Cell 4 & Cell 7）

```
+---------------------------------------------------------------------------------------------------+
|                           配對交易程式核心控制參數一覽 (ReversionNoLoopMod)                        |
+------------------+----------+---------------------------------------------------------------------+
| 參數名稱         | 預設值   | 運作邏輯與量化含義                                                  |
+------------------+----------+---------------------------------------------------------------------+
| entryZscore      | 1        | zScore > +1 沽空價差；zScore < -1 買入價差。                        |
|                  |          | （注：若設為 -1 就會反轉成順勢動量策略。）                          |
| exitZscore       | 0        | 當 zScore 回歸穿過 0（長線均值）時平倉歸零。                        |
| window           | 7        | 計算價差通道均值 (y_hat) 與標準差 (stdSpread) 嘅滾動回看視窗。      |
|                  |          | 可用 V-Ratio 滯後期優化（例如 IYW/GOOGL 由 7 改 10，Sharpe .80->.84）|
| regression       | 1        | 1 = 用線性回歸偽逆矩陣 pinv(X'X) X'y 計滾動均值 y_hat（課程強烈建議 |
|                  |          |     固定為 1）；0 = 用普通簡單移動平均 (Rolling Mean)。             |
| residuals_model  | 0 或 1   | 0 = 簡單對數價差：spread = ln(y) - ln(x)，對沖比率 beta = 1。       |
|                  |          | 1 = 協整殘差價差：spread = ln(y) - beta_t * ln(x)，用滾動回歸       |
|                  |          |     window_hr_reg = 58（且 constant = 0 強制過原點）計動態 beta_t。 |
+------------------+----------+---------------------------------------------------------------------+
```

### 點解 `window_hr_reg = 58`？Green (1991) 回歸最小樣本數法則（`RegressionSampleSize.docx`）
根據 VanVoorhis & Morgan (2007) 引述 **Green (1991)** 嘅兩條經驗法則（`k` 為自變數個數）：
1. **檢驗模型整體擬合度（即 `R^2` / `y_hat` 準確度）：** `N_min = 50 + 8 * k`。
   喺雙資產回歸入面得 `k = 1` 個自變數（`ln(x)`），所以 **`50 + 8(1) = 58`** —— 呢個就係點解程式寫死 `window_hr_reg = 58`！
2. **檢驗個別預測係數顯著性（即 `beta` 值準確度）：** `N_min = 104 + k`。
   當 `k = 1`，需要最少 **`105`** 個樣本（亦解釋咗代碼註釋寫嘅 `105`）。

### 開啟 `residuals_model = 1` 嘅兩大實戰複雜性（Part 2 SL25 & SL29）
1. **方向不對稱性（`y ~ x` 同 `x ~ y` 結果唔同）：**
   如果 `residuals_model = 0`，`ln(y) - ln(x)` 互換只係正負號反轉，交易結果完全一樣。但當 `residuals_model = 1`，用 `x` 預測 `y` 同用 `y` 預測 `x` 得出嘅斜率 `beta_t` 同殘差並唔對稱！所以 `ReversionYesLoopMod` 必須跑**兩個迴圈**（`"yfirst"` 同 `"xfirst"`）。
2. **動態倉位與美元中性損益會計（`ReturnCalculationsForPairTrading.xlsx`）：**
   每做 1 單位價差，必須買／沽 `+1` 份 `y` 同 `-rolling_hedge_ratio` 份 `x`。

### 精確美元資金配置與 P&L 會計鏈（Cell 7 & `ReturnCalculationsForPairTrading.xlsx`）
設 `numUnits` 為倉位狀態（`+1` 做多價差、`-1` 做空價差、`0` 空倉），並用前向填充 `pad` 維持持倉直到觸發平倉：
1. **各 ETF 美元配置金額：**
   * `positions_x = -1 * rolling_hedge_ratio * x * numUnits`
   * `positions_y = y * numUnits`
2. **每日美元盈虧 P&L（嚴格用昨日 `t-1` 持倉，杜絕未來函數 Look-Ahead Bias）：**
   * `pnl_x = (x_t - x_{t-1}) * positions_x_{t-1} / x_{t-1}`
   * `pnl_y = (y_t - y_{t-1}) * positions_y_{t-1} / y_{t-1}`
   * `pnl = pnl_x + pnl_y`
3. **總市場暴露資金（Gross Market Value, GMV 分母）：**
   * `portfolio_cost (GMV) = |positions_x| + |positions_y|`
4. **每日組合回報與複合資金曲線：**
   * `port_rets = pnl / portfolio_cost_{t-1}`
   * `I_t = cumprod(1 + port_rets)`
   * 年化夏普比率採用 `trading_periods = 254`：`Sharpe = mean(port_rets) / std(port_rets) * sqrt(254)`。

### SQLite ETF 資料庫與雙層迴圈掃描（`ReversionYesLoopMod_DISTRIBUTED.ipynb`，Part 2 SL26–SL33）
* **資料庫設置（`instructions_for_setting_up_ETF_name_DB.txt`）：**
  * 將 `PythonData.db` 放喺 `C:\sqlite\PythonData.db`（Windows Python 字串記得用雙斜槓 `'C:\\sqlite\\PythonData.db'`；Mac/Linux 用正斜槓）。
  * 用 **DB Browser for SQLite** 瀏覽：入面有 `etftable` 同備份 `etftable2`，欄位包括 `FundName`、`Ticker`、`Asset Class`、`Strategy`、`Niche`、`Focus` 等。
* **SQL 查詢與配對窮舉：**
  * 範例：`sql = 'SELECT Ticker FROM etftable WHERE "Asset Class" = "Currency";'`（亦可查 `"Niche" = "Energy"`、`"Focus" = "Silver"`、`"Focus" = "Copper"` 等）。
  * 用 `pd.read_sql(sql, conn)` 抽出名單，再用 `itertools.combinations(tickers, 2)` 產生全部 `N*(N-1)/2` 個配對，只有 `Sharpe > 0.50` 先將資金曲線圖儲存去 `Results/` 資料夾。
* **ETF 對 ETF vs. ETF 對成分股（Part 2 SL33）：**
  `PythonData.db` **只收錄 ETF 代號**，唔包含 ETF 入面嘅個股。如果想做「ETF vs 成分股」（好似 `IYW` vs `GOOGL`），要自己去 iShares 等官網下載成分股清單再加上 ETF 本身代號。但實務上，**ETF 對 ETF 嘅資金曲線通常比 ETF 對個股更穩定、波動更細**。

---

## 6. 三大均值回歸統計檢驗全面對比（V-Ratio vs. ADF vs. Half-Life，Part 2 SL20–SL24 & `S9 G`）

喺 `ReversionNoLoopMod_DISTRIBUTED.ipynb` 底部，程式提供咗三個函數用嚟驗證價差係咪均值回歸同埋調校 `window`：

```
+---------------------------------------------------------------------------------------------------+
|                     三大均值回歸統計檢驗橫向對比（以 IYW vs. GOOGL 實戰為例）                       |
+-------------------+---------------------------+---------------------------+-----------------------+
| 對比維度          | 1. 方差比檢驗 (ff.vratio) | 2. ADF 單根檢驗 (adfuller)| 3. 半衰期 (Half-Life) |
+-------------------+---------------------------+---------------------------+-----------------------+
| 虛無假設 / 原理   | 價差係隨機漫步 (VR = 1)   | 價差有單根（非平穩隨機）  | 擬合 AR(1)/OU 速度    |
|                   |                           |                           | deltaY = lambda*Y_t-1 |
| 核心公式 / 標準   | VR(q) = Var(r_q)/(q*Var_1)| 統計量必須比臨界值「更負」| Half-Life =           |
|                   | 要 VR < 1, |z| >= 1.24    | （90% 置信臨界值 = -2.56）| -ln(2) / lambda       |
|                   | (90%) 或 >= 1.64 (95%)    |                           | 目標 <= 30 日         |
|                   | p-val <= 0.10             |                           | （2*HL ~ 完全回歸）   |
| 最少樣本要求      | length >= 100 * lag       | 常需 3 倍數據先夠檢驗力   | 同價差序列長度一致    |
| IYW/GOOGL 實測    | lag=7: |z|=1.45 (92%,p=7%)| len=700: 統計量 = -1.89   | 半衰期 = 57 日        |
| (Part 2 SL20-24)  | lag=10: |z|=1.53 (94%)    | （未能拒絕；用 3x 數據    | （偏長，高於 <= 30）。|
|                   | window 由 7 改 10，       | len=2100 變 -2.72 過關，  | 設 window=60 表現反而 |
|                   | Sharpe 由 0.80 升至 0.84  | 但舊數據已同現況脫節！）  | 輸俾短視窗 window=10！|
| 課程最終評價      | 綜合表現最佳：短樣本檢驗力| 檢驗力低（Low Power）：   | 適合做直覺參考，但長  |
|                   | 強，直接定出最佳短視窗。  | 成日誤判「無法拒絕隨機」；| 視窗令空倉暴露喺長期  |
|                   |                           | 強行拉長歷史會引入過時結構| 偏離同夾倉風險之下。  |
+-------------------+---------------------------+---------------------------+-----------------------+
```

* **ADF `regression` 參數設定規則（Part 2 SL22）：** 先睇價差走勢圖。如果見到有線性趨勢，設 `regression='c'`（包含常數項）；如果無明顯趨勢，改設 `'nc'`（無常數無趨勢）。
* **點解回看視窗一定要保持偏短？（Part 2 SL24）：** 因為配對交易涉及**沽空（Shorting）**，風險極高。用 V-Ratio 揀出 `10` 日（約兩週）嘅短視窗，遠勝半衰期提示嘅 `60` 日（約三個月），能更快捕捉最新市場結構並減低長期單邊偏離風險。

---

## 7. 真實市場限制、工程陷阱與程式碼審計備忘

1. **結構性破裂與無限期偏離風險（Part 1 SL150）：**
   就算兩隻股票歷史上再似（`KO/PEP`、`WMT/TGT`），世上**無任何法則規定佢哋一定要重聚**。併購、會計醜聞或行業顛覆都可能令價差長期甚至永久脫軌。對策：
   * 必須靠回歸通道 `zScore` 客觀執行買賣，唔好憑感覺死扛。
   * 必須設止損與嚴格倉位上限。
   * **同時分散交易多組配對**，化解單一配對突發黑天鵝。
2. **單規則 vs. 多規則 WRC 嘅實務落差：**
   程式入面嘅 `WhiteRealityCheckFor1.py` 係針對**單一規則**做檢驗。當你喺 `ReversionYesLoopMod` 掃完幾十對再揀最好嗰 3 對出嚟跑 WRC 時，仍然存在一定程度嘅數據挖掘偏差，因此需要配合樣本外測試（Out-of-Sample）同較低嘅 `p-value` 門檻把關。
3. **課程原始碼審計 —— 必須留意嘅細節與 Bug：**
   * **`ReversionNoLoopMod_DISTRIBUTED.ipynb` Cell 7 去趨勢計算 Bug：**
     原始程式碼中 `df1["price_change_y_DETREND"] = df1["y"] - df1["y"].shift(1)` 錯手用咗未去趨勢嘅原始 `df1["y"]`，而唔係 `df1["y_DETREND"]`（`x` 嗰邊則正確用咗 `x_DETREND`）。做作業跑 WRC 前建議修正為 `df1["y_DETREND"] - df1["y_DETREND"].shift(1)`，確保兩邊都真正完成去趨勢。
   * **`functions.py` `half_life()` vs. `halfLife_burak_mod.py` 符號差異：**
     `halfLife_burak_mod.py` 使用標準 Ornstein-Uhlenbeck 寫法（`ylag = shift(1)`、`deltaY = in - ylag`、`-np.log(2)/lam`）；而 `functions.py` 嘅 `half_life()` 用咗 `ts[1:]` 同 `+log(2)/beta[0]`，解讀半衰期時要留意正負號同方向。
   * **繪圖先後次序：** 喺 Matplotlib 入面，如果先叫 `plt.show()` 再叫 `plt.savefig()`，畫布會被清空並存成空白圖片（Cell 7 註釋亦有特別提醒），必須先 `savefig()` 後 `show()`。
   * **`yfinance` 下載穩定性：** 用 `time.sleep(2)` 控制請求頻率，並即刻儲存 `.csv` 本地備份，避免 Yahoo Finance 斷線或格式變動影響回測。

---

## 8. Session 9 課堂練習、功課路線圖與高頻複習問題

### Session 9 課堂練習要求（`S.9 A README FIRST (MOD).docx`）
* **要求：** 用幾行文字分別總結 Part 1 Presentation **頭 5 個部分（SL1–SL100）**（Part 2 無課堂練習）：
  1. **Discussion 1 (SL1–SL7)：** 市場非隨機性點解造就統計套利機會（LTCM vs. Medallion Fund）。
  2. **Discussion 2 (SL8–SL32)：** Lo & MacKinlay V-Ratio 檢驗原理（`VR < 1` 均值回歸、`VR > 1` 趨勢）及環球指數／標普 500 非隨機實證。
  3. **Discussion 3 (SL33–SL44)：** 三大規則檢驗對比：Pesaran-Timmermann（淨睇方向）、Anatolyev-Gerko（方向＋幅度）、White's Reality Check（檢驗回報係咪異常優秀而非撞彩）。
  4. **Discussion 4 (SL45–SL74)：** 單一規則 WRC 步驟：拔靴定理、價格去趨勢、規則回報零中心化、5,000 次等長有放回重抽。
  5. **Discussion 5 (SL75–SL100)：** 多規則 WRC 對抗數據挖掘偏差：跨規則同步抽取交易日期、各自零中心化後記錄每次抽樣嘅「最大值」，得出 `max` 分佈計 `p-value`。

### Homework 9 實戰路線圖（`README HOMEWORK ON PAIRS TRADING & V RATIO.docx`）
* **Part (I) 必做 — ETF 配對掃描與統計驗證（1 頁報告）：**
  1. 用 DB Browser for SQLite 打開 `C:\sqlite\PythonData.db`（`etftable`），揀 **3 至 6 個 ETF 主題家族**（例如 `Asset Class = "Currency"`、`Niche = "Energy"`、`Focus = "Silver"`）。
  2. 每個家族跑一次 `ReversionYesLoopMod_DISTRIBUTED`，每組揀出 **Sharpe > 0.50** 且資金曲線最平滑穩定嘅配對，最終選出 **3 對（每個家族 1 對）**。
  3. 將呢 3 對放入 `ReversionNoLoopMod_DISTRIBUTED` 跑完整指標（年化回報、CAGR、Sharpe）、**White's Reality Check `p-value`**（目標 `< 0.10`）、以及 **V-Ratio、ADF、Half-Life**，並透過 V-Ratio `lag` 優化 `window` 參數。
* **Part (II) 選做但強烈建議 — 環球市場指數 V-Ratio 測試（1 頁報告）：**
  * 用 `functions.vratio`（測試 `lag = 2, 3, 4, 5`）檢驗 `SPY`、`QQQ`、`IWM` 同埋 11 個國際市場指數對應 ETF（南非、印尼、墨西哥、斯里蘭卡、俄羅斯、印度、新加坡、比利時、道指等），判斷佢哋係隨機漫步（`VR ~ 1`）、均值回歸（`VR < 1`）定趨勢延續（`VR > 1`），並檢查 `pval <= 0.15`。

### 高頻考核／自測重點（Active Recall）
1. **點解 `VR(q) < 1` 代表均值回歸？** 因為連續回報之間呈負自相關（`Cov < 0`），升完就回吐、跌完就反彈，令 `q` 期總方差增長慢過單期方差嘅 `q` 倍。
2. **如果測試 `lag = 10`，V-Ratio 最少要幾多日數據？** 至少 `100 * 10 = 1,000` 日（`n / lag >= 100`）。
3. **喺 WRC 入面，Detrending 同 Zero-Centering 有咩分別？** Detrending 喺回測前抽走資產價格長期趨勢；Zero-Centering 喺回測後抽走策略本身嘅平均日回報，令抽樣桶符合 `H0: 期望回報 = 0`。
4. **點解多規則 WRC 每次抽樣都要攞所有規則入面嘅「最大值（Max）」？** 因為數據挖掘本身就係喺 `N` 條規則入面揀最高分嗰條，所以虛無分佈必須反映「零預期回報宇宙中最佳幸運兒」嘅極值分佈。
5. **點解 `residuals_model = 1` 將回歸視窗 `window_hr_reg` 設為 `58`？** 根據 Green (1991) 檢驗整體回歸擬合度公式 `N >= 50 + 8k`，單變數 `k = 1` 得出 `50 + 8 = 58`。
6. **點解課程認為 V-Ratio 比 ADF 同 Half-Life 更適合用來調校配對交易視窗？** ADF 檢驗力低，成日要拉長 3 倍歷史數據先過關（引入過時市場結構）；Half-Life 計出嚟嘅視窗往往太長（例如 57 日），會放大沽空倉位嘅長期偏離風險；只有 V-Ratio 能精準指出短期有效均值回歸週期（例如 10 日）。
