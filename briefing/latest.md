# 每日港股盤前簡報（2026-12-23）

> 數據時點：港股 2026-12-22 收盤 ｜ 美股收市 Dec 22 04:36PM EST ｜ 採集 2026-12-23 08:49 HKT
> 採集時窗：盤前窗（2026-12-23 08:49（北京/港時間））｜ 美股盤後口徑：live ｜ 本期預測對應交易日：2026-12-23
> 生成方式：GitHub Actions（手動或外部定時器觸發）+ nvidia · nvidia/nemotron-3-ultra-550b-a55b
> 說明：文中數據表一律由程式產生並注入，模型僅作解讀；標記 suspect 的數據僅供參考

> **時窗說明：** 標準盤前窗：預測對應今日開盤（注意：2026-12-22 的盤後時段仍在進行（ET 16:00–20:00），數值為進行中快照，非最終收市價；美股盤後時段進行中（19:49 ET）：盤後數值為進行中快照）

**數據可用性提示：**

- 時窗/口徑：美股盤后可能仍在進行：本輪 AH 數值為進行中快照
- 時窗/口徑：美股時窗：美股盤後時段進行中（19:49 ET）：盤後數值為進行中快照

---


> ⚠️ 本期校驗未完全通過：數據異常：美股盤后可能仍在進行：本輪 AH 數值為進行中快照；數據異常：美股時窗：美股盤後時段進行中（19:49 ET）：盤後數值為進行中快照
## 1. 隔夜美股盤後分析  
**總判斷**：美股三大指數常規盤收跌，科技股領跌，但盤後普遍反彈，期指（ES/NQ）微升，富時A50升0.25%，對港股開盤構成輕微正面傳導。  
- 納指常規盤跌1.08%，科技ETF（XLK）跌2.28%，輝達跌4.6%但盤後回升0.78%；金融、能源、必需消費板塊常規盤上漲。  
- 美股盤後（live快照，ET 19:49）七巨頭多數轉紅，標普500期貨升0.08%、納指期貨升0.17%、A50期貨升0.25%，VIX期貨跌0.35%。  
- 隔夜方向以期指為準：外圍微升，預期港股高開機會較大，但美股盤後仍在進行中，延續性存疑。

## 2. 宏觀與資產  
**總結**：美債收益率曲線正斜率（10Y-3M +68bp，無倒掛），美元指數106.13微跌，黃金升0.26%至3617，原油持平，VIX現貨17.35低位，風險偏好偏暖。VHSI暫缺。

## 3. 夜期與期指  

### 期貨/夜期影響（可能性最高嘅結論）

- 四象限：**價升OI增（新多）**——近零 edge（5日超額 -0.05%）；OI 增加本身無方向信息
- 殺倉事件：今日冇（殺倉/吸收信号只喺殺倉日有意義）
- 週內：週一收漲 → 週三至週五歷史上偏弱（−0.76%、勝率 31%、p=0.014）
- 槓桿情緒：恒指期貨總 OI 173,285 張（日 +1,358 張）
- 沽空情緒：全市場沽空比率 18.84% vs 20日中位 20.16%（中性帶）

> 口徑：四象限/假買盤/殺倉見用戶實測報告；結論係概率標籤、唔係方向預測。
**總結**：恒指夜期收22431，較現貨收盤（22231）升水200點（約0.9%），隱含高開約200點；  
- 夜期升水水平：200點（derived.open_bias.implied_gap_pts）。  
- 方向指向：外圍期指微升配合夜期升水，開盤偏向高開，但需留意換月導致OI失真。  
- OI數據：已結算日16,729張，夜盤即時23,331張（未定稿），程式標記roll_suspect。

## 4. 南向資金  
**總結**：最近結算日（12月22日）淨流出14.1億人民幣（滬股通+23.0億、深股通-37.1億），連續1日流出，近5日累計流出39.6億，資金面偏緊。

## 5. CCASS 核心權重持倉變動  
**總結**：五隻權重股增減倉方向分歧：騰訊（00700）外資託管（BNP、UBS）淨增、滬深港通（A00003）微增；阿里（09988）滙豐大增1592萬股但花旗減1244萬股；追蹤基金（02800）因換月出現中登（A00003）大減1.99億、法巴（ABN）大增1.98億；中移動（00941）滙豐減235萬、中登（A00004）增129萬。整體無單邊主導信號。

## 6. 牛熊證街貨分布分析  

### 牛熊證街貨結構（累計掃蕩表）

現貨 22,231（2026-12-22 收市）｜全邊：牛 5,439 張（38.3%）／熊 8,774 張（61.7%）｜口徑：精確收回價

| 幅度 | 約點數 | 向下掃到 | 向上掃到 | 累計掃牛證     | 累計掃熊證     |
|------|--------|----------|----------|----------------|----------------|
| 0.5% | 111 點 |   22,120 |   22,342 |      0（0.0%） |      0（0.0%） |
| 1.0% | 222 點 |   22,008 |   22,453 |      3（0.1%） |    642（7.3%） |
| 1.5% | 333 點 |   21,897 |   22,564 |    501（9.2%） | 1,109（12.6%） |
| 2.0% | 445 點 |   21,786 |   22,675 |   876（16.1%） | 1,583（18.0%） |
| 3.0% | 667 點 |   21,564 |   22,898 | 1,772（32.6%） | 2,808（32.0%） |

- 近場 0–1.5%：上方 1,109 張（12.6%）／下方 501 張（9.2%），最近一道係 22,348（距 0.53%，該檔 12 張） → 日內先受考驗的是上方。
- 第二圈 1.5–2%：下方 +375 張（累計 876，16.1%）／上方 +474 張（累計 1,583，18.0%） → 再走一段才掃到厚料，上方反超。
- 全邊存量：牛 5,439 張（38.3%）／熊 8,774 張（61.7%）；3% 內可用彈藥 下 1,772／上 2,808。

> 日內吸收：今日收盤位置 0.40（收 22,231／高 22,342／低 22,155）；今日冇殺倉事件——吸收檢驗只喺殺倉日有意義
熊證重倉帶22700-22799（699萬張）距現貨519點，牛證重倉帶21500-21599（737萬張）距現貨681點。上破22400-22499（646萬張）易觸發殺熊軋空，回落至21500-21599易殺牛。

## 7. 期權與大戶持倉  

> 倉位規模：大戶長倉 154,264 張（+18.9%）、短倉 151,448 張（+18.6%），長短同增→倉位規模擴大，非方向性；長短淨差 +2,816 張（描述非預測）。
**總結**：恒指期權ATM隱波13.0%（歷史低位），Put-Call IV Skew 3.31（認沽溢價）。大戶持倉淨多2816張（多154,264 vs 空151,448），但回測顯示持倉增減倉（ΔOI）與IV/Skew均無顯著預測邊際（IC全≤0.035、0個顯著檢定），僅作倉位狀態描述。參與者匿名、週頻、僅恒指期貨；

---

### 今日重點觀察清單
1. **開盤缺口回補與箱體震盪**：夜期升水200點，開盤箱體22119-22342，振幅收縮（昨日188點<近5日均值224點），易走區間震盪，突破後再論趨勢。  
2. **熊證重倉帶殺熊風險**：22400-22499帶646萬張熊證距現貨219點，若高開上衝易觸發軋空式反彈。  
3. **南向資金連續流出**：單日-14億、5日-39.6億，若持續流出將壓制反彈高度。  
4. **美股盤後延續性驗證**：美股常規盤科技大跌但盤後普遍回升，需觀察美股今晚收市能否確認反彈，否則高開低走機率增大。  
5. **換月導致期貨OI失真**：主連持倉單日-89%，OI變化不可信，勿以持倉增減判斷方向。

---



## 附錄：散戶反指勝率（与散户拥挤方向相反）

已評估 **26 條**散户单边拥挤信号（另有 1 條待评估、7 條因方向分歧记为中性不下注）：**与散户反向**胜率 17/26 = 65.4%；顺散户方向胜率 9/26 = 34.6%（两者互补，若反指胜率明显>50%，说明散户拥挤方向是反向指标）

分方向看（样本小时仅记录）：散户偏多：反指命中 10/14（71.4%）；散户偏空：反指命中 7/12（58.3%）

> 口徑：散户方向由**代理投票**得出——① 牛熊證街貨占比（与模块 7 同口径；含发行商对冲、T+1）② 南向港股通（纯度中等，研报称反向价值集中在买端）③ 杠反 ETF 份額變化（份额差分就绪后才计入正式票，在此之前只用成交额放量做观察提示）。**≥2 张正式票同向**才记一个方向，否则中性、不下注、不进胜率样本。命中 = 目标交易日恒指收盘相对前收朝**散户方向的反面**变动。样本量小时只能当记录，不能当策略。（用戶要求只作總結：逐日記錄表已移除，記錄仍留在 state 入面。）

---

<details><summary>模型思考過程（推理鏈，可展開）</summary>

```
The user wants a pre-market briefing for Hong Kong stocks based on the provided JSON data. I need to follow the strict formatting rules: 7 modules, each with a level-2 heading (## N. Module Name), conclusion-first, no fabricated numbers, reference data by field names in parentheses, traditional Chinese, concise professional tone. Also need to respect gates: ccass_sig=true, night_sig=true, retail_sig=true, so all modules 3,5,6,7 are active. Module 5 (CCASS) should be 1-2 sentences, not list participants. Module 3 (Night futures) should include basis and direction. Module 6 (CBBC street) should summarize street distribution. Module 7 (Options) should be max 2 sentences, referencing program's inserted analysis.

Also need to output "今日重點觀察清單" (3-5 items) at the end.

Let's parse key data points:

Timing: collected 2026-12-23 00:49 UTC (08:49 HKT), hk_phase=pre_open, target_date=2026-12-23, is_pre_open=true. US afterhours live.

US indices: DJI -0.04%, SPX -0.42%, IXIC -1.08% (regular close). Sectors: Tech -2.28%, Financial +0.55%, Energy +1.49%. Megacaps: NVDA -4.6%, AAPL -0.14%, MSFT +0.03%, GOOGL -0.08%, AMZN +1.19%, META +1.32%, TSLA +0.16%. After-hours: mostly slight rebounds (NVDA +0.78%, GOOGL +0.5%, etc). US futures: ES +0.08%, NQ +0.17%, YM +0.02%, VIX futures -0.35%, A50 +0.25%.

Macro: 10Y yield 5.011%, 5Y 4.853%, 3M 4.33%, spread 10Y-3M +68.1bp (positive slope, not inverted). DXY 106.13 (-0.03%), WTI 84.34 (-0.0%), Gold 3616.7 (+0.26%), VIX 17.35 (+2.06%).

Night futures: HSI futures last 22430.8, cash close 22230.68, basis +200.12 pts (futures premium). Night session (2026-12-23 02:59) vs cash 2026-12-22. Basis suspect false. OI 16729 (settled 2026-12-22), but live OI 23331 for 2026-12-23 (roll suspect -89% due to contract roll). Quadrant: price up OI up (new long) but near zero edge.

Southbound: latest 2026-12-22 total net -14.08bn RMB (sh2hk +22.98, sz2hk -37.07). 5-day sum -39.64bn, streak 1 day outflow.

CCASS diff: status ok, moved for 5 stocks. For 00700: BNP Paribas +1.98M, Standard Chartered -1.31M, Citibank -0.95M, UBS +0.93M, HSBC -0.68M, China Clear (A00003) +0.62M. For 09988: HSBC +15.9M, Citibank -12.4M, BNP -7.1M, Standard Chartered +2.7M, BOC -1.8M, China Clear +1.4M. For 00941: HSBC -2.35M, China Clear (A00004) +1.29M, UBS -1.05M, IB +0.69M, Citibank +0.59M, Standard Chartered +0.31M. For 00005: BNP +1.96M, HSBC -0.92M, UBS +0.91M, China Clear (A00003) -0.91M, Citibank +0.54M, China Clear (A00004) +0.35M. For 02800: China Clear (A00003) -198.8M, ABN Amro +197.7M, BNP +17.2M, Merrill -7.7M, Futu +5.1M, Standard Chartered -0.62M. For 07300: Bright Smart +29k, Futu -22.7k, ABN -14.3k, Chief +7k, Standard Chartered -1k, Yuanta +0.2k.

CCASS analysis missing due to error.

CBBC street: status ok, date 2026-12-22. Bull 38.3%, Bear 61.7%. Bull heavy band 21500-21599 (737.4), Bear heavy band 22700-22799 (699.0). Spot 22230.68. Dist to bull heavy 681 pts, bear heavy 519 pts. 6-day trend: bull -10.4%, bear +5.4%.

Options: IV skew for HSI 3.31 (put IV - call IV), ATM 13.0%. Participant data: long OI 154264, short OI 151448, net long 2816. Verdicts: OI changes no edge (|IC|<=0.035), IV/Skew no edge (0 significant). RV20 13.83%.

Derived: open_bias implied_gap_pts 200.1 (night futures vs cash). Box: range 22119-22342. Oscillation score 1. Reversal risk score 2. Reversal clues: ADR discount narrowing, US megacap regular vs afterhours opposite, yesterday range contraction, 6-day street bear up bull down, yield curve normal.

Flow signals: 00700 real foreign build (high), 09988 no clear signal, 00941 real reduction (high), 00005 real foreign build (high), 02800 real reduction (high), 07300 insufficient data.

Market: HSI futures OI 173285 (+1358), market short ratio 18.84%, HSI chip quadrant price up OI up (new long) but near zero edge. Weekday note: Monday up -> Wed-Fri historically weak.

Now construct modules.

Module 1: Overnight US analysis. Conclusion: US indices mixed, tech weak, after-hours slight rebound, futures slightly up, implying mild positive open for HK. Key points: 1) Nasdaq -1.08%, tech sector -2.28%, NVDA -4.6% but AH +0.78%; 2) US futures ES +0.08%, NQ +0.17%, A50 +0.25%; 3) After-hours mostly green, but US session still in afterhours (live snapshot). Transmission to HK: mild positive bias.

Module 2: Macro & assets. Conclusion: Rates curve normal (10Y-3M +68bp), USD stable, gold up, oil flat, VIX low. No inversion.

Module 3: Night futures & basis. Conclusion: HSI futures at 22431, premium 200 pts vs cash, indicating ~0.9% implied gap up. Basis positive, OI up but roll suspect. Direction: slight upside bias at open.

Module 4: Southbound. Conclusion: Net outflow 14.1bn RMB on 2026-12-22, 5-day cumulative -39.6bn, streak 1 day outflow. Slight negative.

Module 5: CCASS core weight changes. Conclusion: Net changes show mixed signals: 00700 slight foreign build (BNP, UBS), 09988 HSBC large increase but Citibank decrease, 00005 foreign build, 02800 large shift from China Clear to ABN (roll), 00941 slight reduction. Overall no dominant directional signal.

Module 6: CBBC street. Conclusion: Bear certs dominate 61.7% vs 38.3%. Bear heavy band 22700-22799 (519 pts above spot), bull heavy 21500-21599 (681 pts below). 6-day trend: bear +5.4%, bull -10.4%. Upside break above 22400-22499 (646k) could trigger bear squeeze; downside to 21500-21599 (737k) could trigger bull kill.

Module 7: Options & large positions. Conclusion: HSI ATM IV 13.0% (low historically), skew 3.31 (put premium). Large participants net long 2816 contracts (long 154k, short 151k). Backtests show no predictive edge for OI changes or IV/skew.

Now produce final output with headings and bullet points. Ensure no English field paths, use Chinese terms. Provide 今日重點觀察清單 (3-5 items).
```

</details>
