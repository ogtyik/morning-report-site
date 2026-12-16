# 每日港股盤前簡報（2026-12-16）

> 數據時點：港股 2026-12-15 收盤 ｜ 美股收市 Dec 15 04:34PM EST ｜ 採集 2026-12-16 08:48 HKT
> 採集時窗：盤前窗（2026-12-16 08:48（北京/港時間））｜ 美股盤後口徑：live ｜ 本期預測對應交易日：2026-12-16
> 生成方式：GitHub Actions（手動或外部定時器觸發）+ nvidia · nvidia/nemotron-3-ultra-550b-a55b
> 說明：文中數據表一律由程式產生並注入，模型僅作解讀；標記 suspect 的數據僅供參考

> **時窗說明：** 標準盤前窗：預測對應今日開盤（注意：2026-12-15 的盤後時段仍在進行（ET 16:00–20:00），數值為進行中快照，非最終收市價；美股盤後時段進行中（19:48 ET）：盤後數值為進行中快照）

**數據可用性提示：**

- 時窗/口徑：美股盤后可能仍在進行：本輪 AH 數值為進行中快照
- 時窗/口徑：美股時窗：美股盤後時段進行中（19:48 ET）：盤後數值為進行中快照

---


> ⚠️ 本期校驗未完全通過：數據異常：美股盤后可能仍在進行：本輪 AH 數值為進行中快照；數據異常：美股時窗：美股盤後時段進行中（19:48 ET）：盤後數值為進行中快照
## 1. 隔夜美股盤後分析  
**總判斷**：美股三大指數全線顯著下跌，科技七巨頭普遍走弱，盤後期指延續跌勢，指向港股低開。  
- 三大指數：道指 -1.62%、標普 -1.30%、納指 -0.87%（美股正規盤收盤數據，`timing.us_phase=us_afterhours`，盤後仍在進行中）。  
- 板塊：能源 -2.26%、物料 -2.24%、工業 -1.83% 領跌；科技 -0.78% 相對抗跌。  
- 七巨頭：輝達正規盤 -3.56%，盤後再跌 -1.08%；蘋果 -1.5%、微軟 -1.38%、谷歌 -1.51%、亞馬遜 -0.95%、Meta -0.22%、特斯拉 +1.0% 但盤後回吐 -0.28%。  
- 期指代理：ES -0.17%、NQ -0.25%、YM -0.20%、A50 -0.57%、VIX期貨 +1.75%，顯示風險厭惡升溫。  
- 傳導：美股盤後賣壓未緩，ADR 折價擴大（見模組 2），綜合隱含缺口 -244 點（`derived.open_bias.implied_gap_pts`），港股開盤面臨下行壓力。

## 2. 宏觀與資產  
**總結**：利率曲線維持正斜率，美元指數企稳，大宗商品分化，波動率指標處於相對高位。  
- 利率：10 年 4.84%、5 年 4.67%、3 個月 4.27%，10Y-3M 息差 +56.7bp（`derived.rates_curve.spread_10y3m_bp`），**未倒掛**；2 年收益率缺失，2s10s 不作判斷。  
- 美元指數 105.81（-0.11%），WTI 75.52（-0.22%），COMEX 黃金 3719.46（-0.50%）。  
- VIX 現貨 25.40（+3.21%，標記 suspect），以 VIX 期貨 24.17（+1.75%）為參考。  
- VHSI 暫缺（無免費源）。  
- 綜合：宏觀流動性邊際收緩，風險偏好回落，對高貝塔港股構成壓制。

## 3. 夜期與期指  

### 期貨/夜期影響（可能性最高嘅結論）

- 四象限：**價跌OI增（新空）**——近零 edge（20日超額 +0.16%）；必須配價格讀
- 殺倉事件：今日冇（殺倉/吸收信号只喺殺倉日有意義）
- 週內：週一收漲 → 週三至週五歷史上偏弱（−0.76%、勝率 31%、p=0.014）
- 槓桿情緒：恒指期貨總 OI 146,824 張（日 +4,967 張）
- 沽空情緒：全市場沽空比率 20.46% vs 20日中位 20.48%（中性帶）

> 口徑：四象限/假買盤/殺倉見用戶實測報告；結論係概率標籤、唔係方向預測。
**總結**：夜期貼水顯著擴大，基差結構偏空，隱含低開約 244 點。  
- 恒指期貨夜盤收 21,882，現貨參考收市 22,126.36，基差 -244.36 點（`futures.basis`），較前一交易日擴大 63.7 點（`gates.night_basis_chg`）。  
- 夜期與現貨同屬當日數據（`timing.is_pre_open=false`），基差擴大反映隔夜情緒轉弱，非「回補基差」語境。  
- 結算持倉 138,091 張（`futures.oi.oi`），即時夜盤持倉 128,375 張（未定稿）。  
- 唯一開盤缺口估值：`derived.open_bias.implied_gap_pts = -244.4` 點；NQ/ES 跌幅按恒指對納指隔夜 beta≈0.4–0.6 粗算，僅供方向參考。  
- 方向指向：夜期持續貼水，開盤大概率低開，下方關注 22,016（開盤箱體下沿）支撐。

## 4. 南向資金  
**總結**：最新結算日（12 月 15 日）淨流入 102.77 億人民幣，連續 3 日流入，5 日累計 +202.2 億，買盤持續承接。  
- 滬港通 +73.13 億、深港通 +29.64 億，成交額 703.23 億。  
- 近 10 個交易日僅 12 月 7 日單日流出，其餘均為流入，趨勢明確偏多。  
- 圖表顯示 20 日均線向上，資金面對沖外圍賣壓。

## 5. CCASS 核心權重持倉變動  
**總結**：核心權重股呈現機構分化，滬深港通（A00003/A00004）於 2800、00700、09988 顯著增持，投行託管席位多為對沖倉減持。  
- 2800（Tracker Fund）：A00003（滬股通）增持 1.09 億股（+85.9%），ABN AMRO 減持 1.04 億股（-39.8%），北向資金大幅流入。  
- 00700：富途證券（散戶代理）增持 350 萬股（+4.4%），A00004（深股通）增持 347 萬股（+0.7%），花旗、法巴減持。  
- 09988：摩根士丹利增持 1,973 萬股（+20.3%），渣打增持 526 萬股，花旗減持 2,178 萬股，高盛減持 578 萬股。  
- 00005：法巴增持 296 萬股（+3.2%），UBS 減持 204 萬股，滬股通微減。  
- 00941：匯豐增持 456 萬股，法巴減持 393 萬股，深股通微增。  
- 備註：A00003/A00004 為中國結算經港股通滬/深兩條通道，**非「北向」**；投行席位變動多屬對沖調倉，不代表方向性觀點。

## 6. 牛熊證街貨分布分析  

### 牛熊證街貨結構（累計掃蕩表）

現貨 22,126（2026-12-15 收市）｜全邊：牛 6,072 張（42.2%）／熊 8,323 張（57.8%）｜口徑：精確收回價

| 幅度 | 約點數 | 向下掃到 | 向上掃到 | 累計掃牛證     | 累計掃熊證     |
|------|--------|----------|----------|----------------|----------------|
| 0.5% | 111 點 |   22,016 |   22,237 |      0（0.0%） |      0（0.0%） |
| 1.0% | 221 點 |   21,905 |   22,348 |    126（2.1%） |      0（0.0%） |
| 1.5% | 332 點 |   21,794 |   22,458 | 1,402（23.1%） |    435（5.2%） |
| 2.0% | 443 點 |   21,684 |   22,569 | 2,345（38.6%） |    626（7.5%） |
| 3.0% | 664 點 |   21,463 |   22,790 | 3,923（64.6%） | 1,789（21.5%） |

- 近場 0–1.5%：下方 1,402 張（23.1%）／上方 435 張（5.2%），最近一道係 21,968（距 0.72%，該檔 126 張） → 日內先受考驗的是下方。
- 第二圈 1.5–2%：下方 +944 張（累計 2,345，38.6%）／上方 +192 張（累計 626，7.5%） → 再走一段才掃到厚料，下方反超。
- 全邊存量：牛 6,072 張（42.2%）／熊 8,323 張（57.8%）；3% 內可用彈藥 下 3,923／上 1,789。

> 日內吸收：今日收盤位置 0.74（收 22,126／高 22,168／低 22,011）；今日冇殺倉事件——吸收檢驗只喺殺倉日有意義
**總結**：熊證佔比 57.8% 佔優，牛證重倉帶 21,800-21,899（距現貨 -277 點），熊證重倉帶 22,700-22,799（距現貨 +623 點），六日熊增牛減。  
- 街貨比例：牛 42.2% : 熊 57.8%（數據日 12 月 15 日收市後，`cbbc_street.ratio`）。  
- 牛證攻擊目標：21,850（近場最重倉帶），回落至此易觸發殺牛；熊證攻擊目標：22,450（近場最重倉帶），上破易觸發殺熊。  
- 六日趨勢：牛證總量 -17.8%，熊證總量 +1.2%（`derived.structure.bull_6d_net_pct` / `bear_6d_net_pct`），悲觀佔優。  
- 程式已分三層（近場 0–1.5%、第二圈、全邊）給出距離與張數，**不得自行合併結論**上方厚薄。  
- 風險：下方 21,850 有 1,275 張牛證聚集，若開盤急跌觸及將加速下行；上方 22,450 熊證 502 張，突破需較大動能。

## 7. 期權與大戶持倉  

> 倉位規模：大戶長倉 154,264 張（+18.9%）、短倉 151,448 張（+18.6%），長短同增→倉位規模擴大，非方向性；長短淨差 +2,816 張（描述非預測）。
**總結**：隱含波動率處歷史低位（HSI ATM IV 14.8%，3.8 百分位），Put/Call IV 偏度為正（skew 3.23），大戶長短雙增但淨多倉微增，回測顯示無方向邊際。  
- IV 結構：HSI/PHS/MHI ATM IV 均處歷史低分位（3.8%–17.2%），skew 正值反映下行保護需求大於上行投機。  
- 參與者持倉（截至 11 月 20 日週）：長倉 154,264 張（+18.9%）、短倉 151,448 張（+18.6%）、淨長倉 2,816 張（+723），象限「跌市增倉」（新空）。  
- 硬限制：參與者匿名、週頻、僅恒指期貨；HKEX 免費檔無逐行權未平倉，**不可用 IV 或成交量冒充持倉**。  
- 回測證據：持倉量增減倉 1,398 日 IC 全部 |IC|≤0.035；IV/Skew 80 項檢定 0 顯著——**僅為狀態描述，非方向訊號**。  
- 換月跳變標記：單日 |ΔOI|>25% 需標註，不作真加倉解讀。  
- 產品中文名：HSI=恒指期貨、PHS=恒指期貨期權、MHI=小恒指期權、TCH=騰訊期權、ALB=阿里期權。

---

### 今日重點觀察清單
1. **開盤缺口幅度**：夜期隱含 -244 點，實際開盤是否在箱體下沿 22,016 附近企穩。  
2. **牛證殺牛觸發**：若早段跌穿 21,850（牛證最重倉帶），留意加速下行風險。  
  
4. **2800 滬股通巨量增持**：A00003 单日 +85.9% 是否為被動調倉或主動配置，後續持倉變化驗證。  
5. **IV 低位反彈**：HSI ATM IV 14.8% 歷史極低，任何波動率回升將推高期權成本，影響對沖成本與投機傾向。

---



## 附錄：散戶反指勝率（与散户拥挤方向相反）

已評估 **25 條**散户单边拥挤信号（另有 0 條待评估、8 條因方向分歧记为中性不下注）：**与散户反向**胜率 17/25 = 68.0%；顺散户方向胜率 8/25 = 32.0%（两者互补，若反指胜率明显>50%，说明散户拥挤方向是反向指标）

分方向看（样本小时仅记录）：散户偏多：反指命中 10/13（76.9%）；散户偏空：反指命中 7/12（58.3%）

> 口徑：散户方向由**代理投票**得出——① 牛熊證街貨占比（与模块 7 同口径；含发行商对冲、T+1）② 南向港股通（纯度中等，研报称反向价值集中在买端）③ 杠反 ETF 份額變化（份额差分就绪后才计入正式票，在此之前只用成交额放量做观察提示）。**≥2 张正式票同向**才记一个方向，否则中性、不下注、不进胜率样本。命中 = 目标交易日恒指收盘相对前收朝**散户方向的反面**变动。样本量小时只能当记录，不能当策略。（用戶要求只作總結：逐日記錄表已移除，記錄仍留在 state 入面。）

---

<details><summary>模型思考過程（推理鏈，可展開）</summary>

```
The user wants a pre-market briefing for Hong Kong stocks based on the provided JSON data. I need to follow the strict formatting rules: 7 modules, each with a level-2 heading (## N. Module Name), conclusion-first, no fabricated numbers, reference data by field names in parentheses, traditional Chinese, concise professional tone. Also need to respect gates: ccass_sig=true, night_sig=true, retail_sig=true so all modules are active. Must not repeat table numbers, just interpret. Must include "今日重點觀察清單" at end (3-5 items). Let's parse data and write each module.

First, overall judgment: derived.open_bias.implied_gap_pts = -244.4 points (negative gap). US futures down (ES -0.17%, NQ -0.25%, A50 -0.57%). ADR discounts negative (mean -1.985% regular, -2.325% after-hours). Southbound net inflow +102.77bn RMB (latest). CCASS shows significant changes (max pct 85.9% for 02800). Night futures basis change -63.7 (night_sig true). CBBC street: bull 42.2%, bear 57.8%, bull heavy at 21800-21899 (276 pts below spot), bear heavy at 22700-22799 (623 pts above). Options: IV skew positive (put IV > call IV), participant long/short OI increased. Reversal risk score 3 (high). So overall: likely lower open, but with support from southbound inflows and bull cert cluster below. Let's craft.

Module 1: Overnight US analysis. Timing: ah_status=live (after-hours ongoing), us_phase=us_afterhours. Indices: DJI -1.62%, SPX -1.30%, IXIC -0.87%. Sectors: all down, energy -2.26%, materials -2.24%, industrials -1.83%. Megacaps: NVDA -3.56% (after-hours -1.08%), AAPL -1.5%, MSFT -1.38%, GOOGL -1.51%, AMZN -0.95%, META -0.22%, TSLA +1.0% (after-hours -0.28%). Futures: ES -0.17%, NQ -0.25%, YM -0.20%, VIX futures +1.75%, A50 -0.57%. Conclusion: US stocks sold off broadly, tech heavyweights weak, futures point to lower Asia open.

Module 2: Macro & assets. Rates: 10Y 4.84%, 5Y 4.67%, 3M 4.27%, spread 10Y-3M +56.7bp (positive slope, not inverted). DXY 105.81 (-0.11%). WTI 75.52 (-0.22%), Gold 3719.46 (-0.50%). VIX spot 25.40 (+3.21%) but suspect, use futures 24.17 (+1.75%). VHSI unavailable. Conclusion: rates curve normal, USD steady, commodities mixed, vol elevated.

Module 3: Night futures & basis. Night futures (HSI futures) last 21882 vs cash 22126.36, basis -244.36 (discount). Night basis change -63.7 (more discount). OI data: futures OI 138,091 (settled), live 128,375 (ongoing). Implied gap -244.4 pts. Conclusion: night session widened discount, signaling lower open; basis more negative vs previous.

Module 4: Southbound funds. Latest (2026-12-15) net inflow +102.77bn RMB (sh2hk +73.13, sz2hk +29.64). 3-day streak inflows, 5-day sum +202.2bn. Conclusion: sustained northbound buying, supportive.

Module 5: CCASS core holdings changes. Status ok, date 2026-12-15 vs prev 2026-12-14. Key moves: 02800 (Tracker Fund) A00003 +85.9% (108.9M shares), ABN AMRO -39.8%; 00700 Futu +4.4%, A00004 +0.7%, Citi -0.5%; 09988 Citi -0.5%, Morgan Stanley +20.3%, A00004 +0.9%; 00005 BNP +3.2%, UBS -1.0%; 00941 HSBC +0.6%, BNP -5.3%. Note A00003/A00004 are ChinaClear via Shanghai/Shenzhen Connect (not "northbound"). Conclusion: mixed but notable institutional shifts, especially Tracker Fund massive northbound inflow via Shanghai Connect.

Module 6: CBBC street distribution. Status ok, data date 2026-12-15 (T+1). Bull 42.2%, Bear 57.8%. Bull heavy band 21800-21899 (1275.2), 276 pts below spot; Bear heavy 22700-22799 (573.4), 623 pts above. 6-day trend: bull -17.8%, bear +1.2%. Conclusion: bearish skew, downside support at bull cluster, upside resistance at bear cluster.

Module 7: Options & large positions. IV: HSI ATM 14.83% (3.8%ile), skew 3.23 (put>call). PHS ATM 18.00%, skew 2.95. MHI ATM 14.83%, skew 3.70. Participant OI: long 154,264 (+18.9%), short 151,448 (+18.6%), net long 2,816 (+723). Quadrant: falling market rising OI (new shorts). Verdicts: OI changes no predictive edge (|IC|≤0.035), IV/skew no edge (0/80 significant). Conclusion: vol low historically, skew modestly positive, positioning shows new short accumulation but no directional signal.

Now produce final answer with headings and bullet points. Ensure no English field paths, use Chinese terms. Include "今日重點觀察清單" with 5 items.
```

</details>
