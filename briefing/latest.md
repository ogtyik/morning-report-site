# 每日港股盤前簡報（2026-12-18）

> 數據時點：港股 2026-12-17 收盤 ｜ 美股收市 Dec 17 05:04PM EST ｜ 採集 2026-12-18 08:48 HKT
> 採集時窗：盤前窗（2026-12-18 08:48（北京/港時間））｜ 美股盤後口徑：live ｜ 本期預測對應交易日：2026-12-18
> 生成方式：GitHub Actions（手動或外部定時器觸發）+ nvidia · nvidia/nemotron-3-ultra-550b-a55b
> 說明：文中數據表一律由程式產生並注入，模型僅作解讀；標記 suspect 的數據僅供參考

> **時窗說明：** 標準盤前窗：預測對應今日開盤（注意：2026-12-17 的盤後時段仍在進行（ET 16:00–20:00），數值為進行中快照，非最終收市價；美股盤後時段進行中（19:48 ET）：盤後數值為進行中快照）

**數據可用性提示：**

- 時窗/口徑：美股盤后可能仍在進行：本輪 AH 數值為進行中快照
- 時窗/口徑：美股時窗：美股盤後時段進行中（19:48 ET）：盤後數值為進行中快照

---


> ⚠️ 本期校驗未完全通過：數據異常：美股盤后可能仍在進行：本輪 AH 數值為進行中快照；數據異常：美股時窗：美股盤後時段進行中（19:48 ET）：盤後數值為進行中快照
## 1. 隔夜美股盤後分析  
**總判斷**：美股三大指數常規盤集體大幅收高，科技股領漲，但盤後時段獲利回吐明顯，納指期貨轉跌，對港股開盤構成方向性扭力。  
- 道指 +2.21%、標普 +3.19%、納指 +4.14%（常規盤最終值，`timing.ah_status=live` 盤後仍在進行）。  
- 七巨頭常規盤普漲（輝達 +11.75%、微軟 +4.00%、谷歌 +5.23%），盤後多數回落（輝達 -1.67%、谷歌 -1.05%、Meta -0.48%）。  
- 期指方向：ES -0.27%、NQ -0.60%、YM +0.04%、A50 +0.58%，VIX 期貨 +1.58% 顯示短期波動預期上升。  
- 傳導：美股收高利好情緒，但盤後科技回落及 NQ 期貨轉跌，暗示港股高開後承接或轉弱。

## 2. 宏觀與資產  
**總結**：長短利差維持正斜率，美元指數回落，大宗商品分化，波動率指標以期貨為準。  
- 美債 10Y 4.97%、3M 4.28%，息差 +69.1bp（`derived.rates_curve.spread_10y3m_bp` 為正，**未倒掛**）。  
- 美元指數 -0.55% 至 106.03；WTI -0.37% 至 80.61；COMEX 金 -0.71% 至 3707.9。  
- VIX 現貨 -14.26%（標記異常），參考 VIX 期貨 +1.58% 反映風險溢價上升。  
- VHSI 暫缺。

## 3. 夜期與期指  

### 期貨/夜期影響（可能性最高嘅結論）

- 四象限：**價跌OI增（新空）**——近零 edge（20日超額 +0.16%）；必須配價格讀
- 殺倉事件：今日冇（殺倉/吸收信号只喺殺倉日有意義）
- 週內：週一收漲 → 週三至週五歷史上偏弱（−0.76%、勝率 31%、p=0.014）
- 槓桿情緒：恒指期貨總 OI 153,672 張（日 +1,745 張）
- 沽空情緒：全市場沽空比率 18.35% vs 20日中位 20.36%（中性帶）

> 口徑：四象限/假買盤/殺倉見用戶實測報告；結論係概率標籤、唔係方向預測。
**總結**：恒指夜期升水 174 點，隱含高開約 174 點；基差結構偏多，但持倉量尚未結算。  
- 夜期最新 22,047（`futures.futures.last`），較現貨收盤 21,873 升水 174 點（`futures.basis`），`derived.open_bias.implied_gap_pts` 174.4 點。  
- NQ -0.60%、ES -0.27%，按恒指對納指隔夜 beta≈0.4–0.6 粗算，僅作方向參考。  
- 恒指期貨持倉 135,057 張（`futures.oi_live`，**進行中 session**，未計入 ΔOI/分位）。  
- `timing.is_pre_open=true`，不談「回補基差/低開壓力」。

## 4. 南向資金  
**總結**：港股通連續 5 日淨流入，最新單日 +22.35 億元，5 日累計 +329 億元，資金面持續偏多。  
- 已結算日（2026-12-17）滬港 +32.44 億、深港 -10.09 億，合計 +22.35 億（`southbound.latest.total`）。  
- 連續 5 日流入（`derived.flow.south_streak_dir`），5 日合計 +329.07 億（`derived.flow.south_5d_sum`）。

## 5. CCASS 核心權重持倉變動  

| 股票 | 席位 | 類別 | Δ股數 | Δ佔總持股 | 注記 |
|---|---|---|---|---|---|
| 02800 | A00004 CHINA SECURITIES DEPOSITORY AND CLEARING | 北水 | +57,298,000 | +1.012% | Δ≈+1.012% 總持股 |
| 02800 | A00003 CHINA SECURITIES DEPOSITORY AND CLEARING | 北水 | +51,104,500 | +0.903% | Δ≈+0.903% 總持股 |
| 02800 | C00113 ABN AMRO CLEARING BANK N.V. | 未分類 | +38,292,500 | +0.676% | Δ≈+0.676% 總持股 |
| 02800 | C00019 THE HONGKONG AND SHANGHAI BANKING | 混合最大戶 | +23,477,946 | +0.415% | Δ≈+0.415% 總持股 |
| 09988 | C00010 CITIBANK N.A. | 外資託管 | +28,883,312 | +0.175% | Δ≈+0.175% 總持股；連續 4 日減倉 |
| 07300 | C00042 CMB WING LUNG BANK LTD | 未分類 | -26,500 | -0.101% | Δ≈-0.101% 總持股 |
| 02800 | C00033 BANK OF CHINA (HONG KONG) LTD | 本地銀行 | +4,972,257 | +0.088% | Δ≈+0.088% 總持股 |
| 07300 | B01668 BRIGHT SMART SECURITIES INTERNATIONAL | 未分類 | +19,000 | +0.072% | Δ≈+0.072% 總持股 |
| 07300 | C00113 ABN AMRO CLEARING BANK N.V. | 未分類 | +18,800 | +0.072% | Δ≈+0.072% 總持股 |
| 00941 | A00003 CHINA SECURITIES DEPOSITORY AND CLEARING | 北水 | +3,643,000 | +0.064% | Δ≈+0.064% 總持股 |

> 散戶 vs 機構背離（top-seat 口徑、T+1）：散戶券商合計 +1,912,475 股 vs 託管銀行合計 +24,160,462 股（差額 -22,247,987；北水 +114,345,776）。散戶券商合計 vs 託管銀行合計嘅差分（top-seat 口徑、T+1 披露；散戶流入＋機構流出＝派發背離信号）

> 類別席位合計 Δ（股）：外資託管 +19,636,049、投行(對沖) -25,736,084、散戶券商 +1,912,475、中資券商 -1,881,968、北水 +114,345,776、混合最大戶 +33,715,322、未分類 +36,290,800、本地銀行 +4,524,413。⚠ 投行席位多為對沖倉、唔係方向性看法；分類係概率標籤、唔係身份證。
**總結**：北向通道（A00003/A00004）主導增持 02800（Tracker Fund），合計增持逾 1.08 億股，佔總股本約 1.9%；託管銀行與投行席位變動方向分歧。  
- 差分區間 2026-12-16 → 2026-12-17（`ccass_diff.cur_date`），`ccass_diff.status=ok`。  
- 02800：A00004 +5,730 萬股（+83.3%）、A00003 +5,110 萬股（+21.7%）、C00113 +3,829 萬股（+45.3%），北水合計增持佔總股本 ~1.9%。  
- 09988：C00010 +2,888 萬股，但 B01274 -2,887 萬股（投行對沖席位，非方向性）。  
- 00700、00005、00941 變動幅度較小，方向混合。  
- 席位類別合計：北水 +1.14 億、混合最大戶 +3,372 萬、未分類 +3,629 萬、投行(對沖) -2,574 萬、本地銀行 +452 萬、散戶券商 +191 萬、中資券商 -188 萬（`ccass_analysis.categories`）。

## 6. 牛熊證街貨分布分析  

### 牛熊證街貨結構（累計掃蕩表）

現貨 21,873（2026-12-17 收市）｜全邊：牛 5,896 張（41.5%）／熊 8,295 張（58.5%）｜口徑：精確收回價

| 幅度 | 約點數 | 向下掃到 | 向上掃到 | 累計掃牛證     | 累計掃熊證     |
|------|--------|----------|----------|----------------|----------------|
| 0.5% | 109 點 |   21,763 |   21,982 |      0（0.0%） |      0（0.0%） |
| 1.0% | 219 點 |   21,654 |   22,091 |   620（10.5%） |      0（0.0%） |
| 1.5% | 328 點 |   21,545 |   22,201 | 1,482（25.1%） |    551（6.6%） |
| 2.0% | 437 點 |   21,435 |   22,310 | 2,617（44.4%） |    802（9.7%） |
| 3.0% | 656 點 |   21,216 |   22,529 | 3,792（64.3%） | 1,735（20.9%） |

- 近場 0–1.5%：下方 1,482 張（25.1%）／上方 551 張（6.6%），最近一道係 21,708（距 0.75%，該檔 57 張） → 日內先受考驗的是下方。
- 第二圈 1.5–2%：下方 +1,135 張（累計 2,617，44.4%）／上方 +251 張（累計 802，9.7%） → 再走一段才掃到厚料，下方反超。
- 全邊存量：牛 5,896 張（41.5%）／熊 8,295 張（58.5%）；3% 內可用彈藥 下 3,792／上 1,735。

> 日內吸收：今日收盤位置 0.68（收 21,873／高 21,928／低 21,757）；今日冇殺倉事件——吸收檢驗只喺殺倉日有意義
**總結**：熊證佔比 58.5% 佔優，重倉帶在 22,400–22,499（809 萬張），距現貨 577 點；最近攻擊帶為熊證 22,100–22,199（510 萬張，距現貨 277 點），牛證攻擊帶 21,600–21,699（695 萬張，距現貨 223 點）。雙邊 6 日街貨均減少（牛 -19%、熊 -5.8%）。  
- 數據日 2026-12-17 收市後（`cbbc_street.date`），牛 41.5% : 熊 58.5%（`cbbc_street.ratio`）。  
- 牛證最重倉帶 21,500–21,599（1,101 萬張），熊證最重倉帶 22,400–22,499（809 萬張）。  
- 近場攻擊帶：熊 22,100–22,199（510 萬張，+277 點）、牛 21,600–21,699（695 萬張，-223 點）。  
- 6 日趨勢：牛證總量 7,275→5,895（-19%），熊證 8,804→8,297（-5.8%）（`cbbc_street.history`）。

## 7. 期權與大戶持倉  

> 倉位規模：大戶長倉 154,264 張（+18.9%）、短倉 151,448 張（+18.6%），長短同增→倉位規模擴大，非方向性；長短淨差 +2,816 張（描述非預測）。
**總結**：恒指期權 ATM IV 13.89%（歷史 2.7% 分位，極低），Skew 3.41；大戶長短倉雙增（長 +18.9%、短 +18.6%），淨長倉 2,816 張（+723），市場處於「跌市增倉」象限。回測顯示持倉增減倉與 IV/Skew 均無預測邊際。  
- HSI 期權 ATM IV 13.89%（`options_pos.analysis.iv.by_underlying.HSI.series[2].atm`），Skew 3.41。  
- 參與者持倉（截至 2026-11-20 週）：長倉 154,264 張（+18.9%）、短倉 151,448 張（+18.6%）、淨長 2,816 張（`options_pos.analysis.participant`）。  
- 硬限制：參與者**匿名**、**每週**、只**恒指期貨**；HKEX 免費檔無 per-strike OI，不可用 IV/成交量代替持倉。  
- 產品中文名：HSI=恒指期貨、PHS=恒指期貨期權、MHI=小恒指期權、TCH=騰訊期權、ALB=阿里期權。  
- 回測結論：ΔOI 對前瞻收益 IC 全部 |IC|≤0.035；IV/Skew 80 個檢定 0 顯著（`options_pos.analysis.verdicts`）。

---

### 今日重點觀察清單
1. **開盤缺口**：夜期隱含高開 ~174 點，實際開盤價是否落在箱體區間（21,756–21,989）內。  
2. **科技權重承接**：美股盤後七巨頭回落、NQ 期貨 -0.6%，騰訊/美團/小米等權重股開盤強弱將定調全日。  
  
4. **牛熊證攻擊帶**：現貨若向上觸及 22,100–22,199 熊證密集區（+277 點），或向下測試 21,600–21,699 牛證密集區（-223 點），易引發短線殺單。  
5. **期權 IV 極低**：ATM IV 僅 13.89%（歷史 2.7% 分位），若波動率回升，期權買方獲利、賣方被動對沖可能放大波動。

---



## 附錄：散戶反指勝率（与散户拥挤方向相反）

已評估 **26 條**散户单边拥挤信号（另有 1 條待评估、8 條因方向分歧记为中性不下注）：**与散户反向**胜率 17/26 = 65.4%；顺散户方向胜率 9/26 = 34.6%（两者互补，若反指胜率明显>50%，说明散户拥挤方向是反向指标）

分方向看（样本小时仅记录）：散户偏多：反指命中 10/13（76.9%）；散户偏空：反指命中 7/13（53.8%）

> 口徑：散户方向由**代理投票**得出——① 牛熊證街貨占比（与模块 7 同口径；含发行商对冲、T+1）② 南向港股通（纯度中等，研报称反向价值集中在买端）③ 杠反 ETF 份額變化（份额差分就绪后才计入正式票，在此之前只用成交额放量做观察提示）。**≥2 张正式票同向**才记一个方向，否则中性、不下注、不进胜率样本。命中 = 目标交易日恒指收盘相对前收朝**散户方向的反面**变动。样本量小时只能当记录，不能当策略。（用戶要求只作總結：逐日記錄表已移除，記錄仍留在 state 入面。）

---

<details><summary>模型思考過程（推理鏈，可展開）</summary>

```
The user wants a pre-market briefing for Hong Kong stocks based on the provided JSON data. I need to follow the strict formatting rules: 7 modules, each with a level-2 heading (## N. Module Name), conclusion-first, no fabricated numbers, reference data by field names in parentheses, traditional Chinese, concise professional tone. Also need to respect gates: ccass_sig=true, night_sig=true, retail_sig=true so all modules are active. Must not repeat table numbers, just interpret. Must include "今日重點觀察清單" at end (3-5 items). Let's analyze each module.

First, note timing: collected 2026-12-18 00:48 UTC (08:48 HKT), hk_phase=pre_open, target_date=2026-12-18. So it's pre-market for 2026-12-18. US market: us_phase=us_afterhours, ah_status=live (after-hours still ongoing). So US indices closed regular session, after-hours ongoing. Need to phrase accordingly.

Module 1: 隔夜美股盤後分析. US indices: DJI +2.21%, SPX +3.19%, IXIC +4.14% (regular close). After-hours: tech sector (XLK) -1.2%, others slightly up/down. Megacaps: NVDA +11.75% regular, after-hours -1.67%; AAPL +0.66% regular, after-hours +0.19%; MSFT +4.0% regular, after-hours -0.02%; GOOGL +5.23% regular, after-hours -1.05%; AMZN +3.65% regular, after-hours -0.26%; META +3.82% regular, after-hours -0.48%; TSLA +3.43% regular, after-hours -0.46%. So regular session strong, after-hours mixed with tech pulling back. Futures: ES -0.27%, NQ -0.60%, YM +0.04%, VIX futures +1.58%, A50 +0.58%. Since ah_status=live, need to say "截至 19:48 ET 的盤後進行中快照". Also us_phase_note: "美股盤後時段進行中（19:48 ET）：盤後數值為進行中快照". So module 1 conclusion: US stocks closed strongly higher led by tech, but after-hours seeing profit-taking in megacaps; futures point to slightly lower open for US, A50 up modestly. Transmission to HK: positive US close supportive, but after-hours fade and NQ futures down may weigh.

Module 2: 宏觀與資產. Rates: 10Y 4.971%, 5Y 4.805%, 3M 4.280%, spread 10Y-3M +69.1bp (positive slope, not inverted). DXY -0.55% to 106.03. WTI -0.37% to 80.61. Gold -0.71% to 3707.9. VIX spot -14.26% (suspect), VIX futures +1.58%. So conclusion: rates curve steepening, USD weaker, commodities mixed, vol elevated via futures.

Module 3: 夜期與期指. HSI futures last 22047.03, cash close 21872.67, basis +174.36 (futures premium). Night session (futures as of 2026-12-18 02:59:56) up 0.49% vs prev close 21940. Basis suspect false. OI 135,057 (live, not settled). Since timing.is_pre_open=true, we can mention implied gap. derived.open_bias.implied_gap_pts = 174.4. Also NQ -0.6%, ES -0.27%, beta 0.4-0.6. So conclusion: night session higher, basis positive, implying gap up ~174 points at open. But note OI live not settled.

Module 4: 南向資金. Latest (2026-12-17): total net inflow 22.35bn RMB (sh2hk 32.44, sz2hk -10.09). 5-day streak of inflows (south_streak_dir="流入", south_streak_days=5). 5-day sum +329.07bn. So conclusion: sustained inflows for 5 days, latest modest net inflow.

Module 5: CCASS 核心權重持倉變動. ccass_diff.status=ok, date 2026-12-17 vs prev 2026-12-16. Key moves: 02800 (Tracker Fund) saw massive northbound inflows via A00004 +57.3M shares (+83.3%), A00003 +51.1M (+21.7%), C00113 +38.3M (+45.3%). Also 09988: C00010 +28.9M, but B01274 -28.9M. 00700: mixed. 00005: C00010 +2.66M. Overall, northbound (A00003/A00004) strong buying in 02800. Need to summarize: northbound channels (A00003/A00004) led significant increases in Tracker Fund (02800), while custodian banks mixed. Since gates.ccass_sig=true, write normal.

Module 6: 牛熊證街貨分布分析. cbbc_street.status=ok, date 2026-12-17. Bull 41.5%, Bear 58.5%. Bull heavy band 21500-21599 (1100.7), bear heavy 22400-22499 (809.3). Spot 21872.67. Distance to bull heavy: 323 pts below; to bear heavy: 577 pts above. Attack bear band 22100-22199 (510.0) at 277 pts above; attack bull band 21600-21699 (695.4) at 223 pts below. 6-day trend: both decreasing (bull -19%, bear -5.8%). So conclusion: bear certs dominate, heavy bear band at 22400-22499, but nearest attack band is bear at 22100-22199 (277 pts away). Bull heavy band lower at 21500-21599 (323 pts away). Both sides reducing.

Module 7: 期權與大戶持倉. options_pos.analysis: IV for HSI atm 13.89% (rank 2.7%, low), skew 3.41. Participant data: long OI 154,264 (+18.9%), short OI 151,448 (+18.6%), net long 2,816 (+723). Market OI 170,646. Quadrant: 跌市增倉 (price down OI up). Verdicts: OI changes no predictive edge (|IC|<=0.035), IV/Skew no edge (0 significant). Also roll_suspect? Not flagged. Need to mention hard limits: anonymous, weekly, only HSI futures; no per-strike OI. Also note product names: HSI=恒指期貨, PHS=恒指期貨期權, MHI=小恒指期權, TCH=騰訊期權, ALB=阿里期權.

Now produce final output with headings. Ensure no English field paths in parentheses, use Chinese descriptors. Use derived.open_bias.implied_gap_pts as "隱含跳空 174 點". Use timing.ah_status live. Use gates all true.

Let's write.
```

</details>
