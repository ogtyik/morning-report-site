# 每日港股盤前簡報（2027-01-01）

> 數據時點：港股 2026-12-31 收盤 ｜ 美股收市 Dec 31 04:30PM EST ｜ 採集 2027-01-01 08:54 HKT
> 採集時窗：盤前窗（2027-01-01 08:54（北京/港時間））｜ 美股盤後口徑：pre_session ｜ 本期預測對應交易日：2027-01-01
> 生成方式：GitHub Actions（手動或外部定時器觸發）+ nvidia · nvidia/nemotron-3-ultra-550b-a55b
> 說明：文中數據表一律由程式產生並注入，模型僅作解讀；標記 suspect 的數據僅供參考

> **時窗說明：** 標準盤前窗：預測對應今日開盤（尚未進入 2027-12-31 的盤後時段（所見為正式盤收盤值）；美股盤後時段進行中（19:54 ET）：盤後數值為進行中快照）

> ⚠️ **數字對賬**：正文有 7 個數字喺當日程式表／數據都搵唔到來源（`695.2張`；`576.5張`；`15.4`；`765萬股`；`3,709萬股`）→ 可能係模型推算或自編，判斷請以程式表為準。

**數據可用性提示：**

- 數據校驗：ADR 所屬美股交易日 ['2027-12-31'] 與本期基準日 2026-12-31 不一致（可能美股休市或行情陈旧，請複核隔夜口徑）（標記為 suspect，請謹慎引用）
- 數據校驗：美股收盤日 2027-12-31 與港股基準日 2026-12-31 相差 -365 天，隔夜口徑可疑（標記為 suspect，請謹慎引用）
- 時窗/口徑：美股時窗：美股盤後時段進行中（19:54 ET）：盤後數值為進行中快照
- 數據校驗：代碼名稱校正：中移動（00941）→ 中國移動（00941）（標記為 suspect，請謹慎引用）
- 數據校驗：數字對賬：7 個數字查唔到程式來源（例：695.2張、576.5張、15.4、765萬股）（標記為 suspect，請謹慎引用）

---


> ⚠️ 本期校驗未完全通過：數據異常：ADR 所屬美股交易日 ['2027-12-31'] 與本期基準日 2026-12-31 不一致（可能美股休市或行情陈旧，請複核隔夜口徑）；數據異常：美股收盤日 2027-12-31 與港股基準日 2026-12-31 相差 -365 天，隔夜口徑可疑；數據異常：美股時窗：美股盤後時段進行中（19:54 ET）：盤後數值為進行中快照；數據異常：代碼名稱校正：中移動（00941）→ 中國移動（00941）；數據異常：數字對賬：7 個數字查唔到程式來源（例：695.2張、576.5張、15.4、765萬股）
## 港股盤前市場簡報｜2027-01-01

### 今日開盤總判斷
**預計低開震盪，下行風險較大。** 美股期指盤前顯著下挫（ES -1.19%、NQ -1.32%），VIX 期貨升 4.01% 反映避險情緒升溫；牛熊街貨熊佔優（57.3%）且上方重貨帶 22,900 僅 176 點，上破易殺熊但需動能；南向資金連續兩日流入（+117.9 億）提供下方支撐。

---
## 1. 牛熊證街貨分布分析

### 牛熊證街貨結構（累計掃蕩表）

現貨 22,773（2026-12-31 收市）｜全邊：牛 5,933 張（42.7%）／熊 7,953 張（57.3%）｜口徑：精確收回價

| 幅度 | 約點數 | 向下掃到 | 向上掃到 | 累計掃牛證     | 累計掃熊證     |
|------|--------|----------|----------|----------------|----------------|
| 0.5% | 114 點 |   22,660 |   22,887 |      0（0.0%） |    230（2.9%） |
| 1.0% | 228 點 |   22,546 |   23,001 |     44（0.7%） | 1,245（15.7%） |
| 1.5% | 342 點 |   22,432 |   23,115 |     56（0.9%） | 1,802（22.7%） |
| 2.0% | 455 點 |   22,318 |   23,229 |    513（8.7%） | 2,152（27.1%） |
| 3.0% | 683 點 |   22,090 |   23,457 | 1,377（23.2%） | 2,882（36.2%） |

- 近場 0–1.5%：上方 1,802 張（22.7%）／下方 56 張（0.9%），最近一道係 22,800（距 0.12%，該檔 91 張） → 日內先受考驗的是上方。
- 第二圈 1.5–2%：下方 +457 張（累計 513，8.7%）／上方 +350 張（累計 2,152，27.1%） → 再走一段才掃到厚料，下方反超。
- 全邊存量：牛 5,933 張（42.7%）／熊 7,953 張（57.3%）；3% 內可用彈藥 下 1,377／上 2,882。

> 日內吸收：今日收盤位置 1.00（收 22,773／高 22,773／低 22,565）；今日冇殺倉事件——吸收檢驗只喺殺倉日有意義

**結論：熊證佔比 57.3% 佔優，上方重貨帶 22,900-22,999（695.2 張）距現貨 22,773 僅 176 點，下方牛證重貨 22,200-22,299（576.5 張）距離 524 點；**  
關鍵支撐：街貨比例（bull_share_pct 42.7 / bear_share_pct 57.3）、重貨帶位置（bull_heavy.band 22200-22299 / bear_heavy.band 22900-22999）、距現貨點數（dist_to_bull_heavy_pts 524 / dist_to_bear_heavy_pts 176）、六日淨變化（bull_6d_net_pct 18.8 / bear_6d_net_pct -8.8）。

## 2. 期權與大戶持倉

> 倉位規模：大戶長倉 154,264 張（+18.9%）、短倉 151,448 張（+18.6%），長短同增→倉位規模擴大，非方向性；長短淨差 +2,816 張（描述非預測）。

<!-- PROGRAM-BLOCK-BEGIN 以下内容由程式產生，數字以此為準 -->
### 期權與大戶持倉

**期權隱含波動率（HKEX 官方 RP006 檔，日終結算口径）**

| 產品 | 系列數 | 參考價（來源） | ATM IV | 5 日 IV 變化 | Skew | Skew 口径 | 標記 |
|---|---|---|---|---|---|---|---|
| 恒指期貨 | 1,764 | 22767.0（期貨行 HSIZ6） | 17.6629% | +0.03 | 2.52 | 標準（put 152／call 97） |  |
| 恒指期貨期權 | 1,852 | 22767.0（別名 HSI（期貨行 HSIZ6）） | 17.4066% | -0.31 | 2.49 | 標準（put 177／call 112） |  |
| 小恒指期權 | 588 | 22767.0（期貨行 MHIZ6） | 17.6629% | +0.03 | 3.0 | 標準（put 68／call 48） |  |
| 騰訊期權 | 880 | 352.8（SP 行） | 31.8966% | -1.75 | 1.19 | 標準（put 28／call 16） |  |
| 阿里期權 | 892 | 81.6（SP 行） | 39.6345% | -7.70 | 1.32 | 標準（put 16／call 10） |  |

> IV 係**市場點樣定價風險**嘅描述，唔係方向訊號。Skew「退化口径」= 未分 call/put，只比較低/高行使價側。

**恒指期貨 Top 10 參與者持倉（HKEX 每週披露，真未平仓張數）**

> 週期：Nov 9 2026 → Nov 13 2026 ／ Nov 16 2026 → Nov 20 2026｜已累積 7 個週期
> 長倉合計 129,739 → 154,264 張（+18.9%）｜佔市場 OI 89.5% → 90.4%
> 短倉合計 127,646 → 151,448 張（+18.6%）｜佔市場 OI 88.06% → 88.75%

| 參與者 | 長倉變化 | 短倉變化 | 長−短（方向性讀法） |
|---|---|---|---|
| Participant 10 | -2.31pp | -0.29pp | -2.02pp |
| Participant 1 | +6.33pp | +4.41pp | +1.92pp |
| Participant 3 | +1.18pp | -0.21pp | +1.39pp |
| Participant 7 | +0.09pp | +1.25pp | -1.16pp |
| Participant 2 | -1.67pp | -2.44pp | +0.77pp |
| Participant 6 | -0.60pp | -0.12pp | -0.48pp |

> ⚠️ 三個硬限制：參與者**匿名**（唔係券商名）、**每週**、只**恒指期貨**（冇期權行權價維度）。長倉同短倉**同時**擴大＝倉位規模擴大（做市／對沖性質），唔係方向性睇多；要睇方向只可以用「長−短」呢一欄，而且佢係描述唔係預測。

**解讀用指標（程式計算，模型照抄、唔准改）**

| 產品 | ATM IV | 歷史分位 | 歷史中位 | 4 週 IV 變化 | Skew | 4 週 Skew 變化 | 20 日已實現波動 | IV−已實現 | 標記 |
|---|---|---|---|---|---|---|---|---|---|
| 恒指期貨 | 17.6629% | 22.3% | 19.55% | 0.44 | 2.52 | -0.73 | 12.7 | 4.96 |  |
| 恒指期貨期權 | 17.4066% | 12.8% | 20.25% | -1.41 | 2.49 | -0.48 | 12.7 | 4.71 |  |
| 小恒指期權 | 17.6629% | 22.5% | 19.51% | 0.44 | 3.0 | -0.34 | 12.7 | 4.96 |  |
| 騰訊期權 | 31.8966% | 69.9% | 28.65% | 3.29 | 1.19 | 0.66 | — | — |  |
| 阿里期權 | 39.6345% | 52.2% | 39.35% | 0.92 | 1.32 | 0.05 | — | — |  |

> 分位口径：HKEX RP006 每週取樣種子 2024-01-05 → 2026-11-25（172 個星期點），唔係日頻分位；**分位唔計自身**（分母係之前 N 個觀測）。「IV−已實現」只用恒指現貨 20 日年化波動對照恒指系數產品，個股期權冇現貨日線 → 留空。

**參與者持倉合計與對照（程式計算）**

| 項目 | 上期末 | 本期末 | 變化 |
|---|---|---|---|
| Top 10 長倉合計 | 129,739 張 | 154,264 張 | +24,525 張（+18.9%） |
| Top 10 短倉合計 | 127,646 張 | 151,448 張 | +23,802 張（+18.6%） |
| 淨差（長−短） | +2,093 張 | +2,816 張 | +723 張 |
| 市場總 OI（由佔比推導） | — | ≈170,646 張 | 兩側推導一致 |
| 同期恒指現貨（2026-11-13 → 2026-11-20） | 23,638 | 22,411 | -5.19% |
| 持倉量×價格象限 | — | — | **跌市增倉** |

> 淨差（長−短）係**持倉規模差**，唔係淨看多／淨看空：參與者兩側同時掛倉（做市／對沖）會把兩邊都推高。象限標籤只描述上週發生咗乜，唔係對下一週嘅判斷。

> 📉 **回測證據**：恒指期貨**持倉量加減倉**回測（新浪主連 2021-03-12 起，1,398 個交易日）：ΔOI1／ΔOI5／ΔOI20 對 1／7／20／60 日前瞻收益嘅 Spearman IC **全部 |IC| ≤ 0.035**，五分位唔單調，組別差異喺 block bootstrap 95% 區間入面 → **冇可用邊際**，只可當倉位狀態描述。

> 📉 **回測證據**：期權 **IV／Skew** 回測（HKEX RP006 每週取樣 151 個樣本日，2024-01-05 → 2026-11-20；5 底層 × 4 特徵 × 4 持有期 = 80 個檢定）：**0 個**檢定嘅 block bootstrap 95% 區間唔跨 0（純隨機已預計會有 ~4 個假陽性）；最大 |IC| = 0.52（阿里 ATM IV 水平 × 60 日）但 CI [-0.36, 0.37] → **冇邊際**。腳本：scripts/backtest_hkex_iv.py --freq we
<!-- PROGRAM-BLOCK-END -->

**結論：恒指期權 ATM IV 17.66%（歷史 22 分位），Skew 2.52 點（四周 -0.73），隱含波動溢價 4.96 點；大戶持倉長倉 15.4 萬張（+18.9%）、短倉 15.1 萬張（+18.6%），淨長增 723 張；現貨週跌 5.2% 屬「跌市增倉」，多空雙向加碼但無方向性邊際。回測顯示 OI 變化與 IV/Skew 均無統計顯著預測力。**  
關鍵支撐：HSI ATM（atm 17.6629, atm_rank 22.3, iv_minus_rv 4.96）、Skew（skew 2.52, skew_chg_4w -0.73）、參與者持倉（long_last 154264, long_chg_pct 18.9, short_last 151448, short_chg_pct 18.6, net_chg 723）、象限（跌市增倉）、回測結論（verdicts：IC 全部 |IC|≤0.035、IV/Skew 0 個檢定顯著）。參與者匿名、週頻、僅恒指期貨；HKEX 免費檔無 per-strike OI，Skew 為日頻代理口徑。

## 3. 隔夜美股盤後分析

<!-- PROGRAM-BLOCK-BEGIN 以下内容由程式產生，數字以此為準 -->
| 品種 | 常規盤收盤 | 漲跌 | 漲跌幅 | 盤後最新 | 盤後漲跌幅 | 盤後時點(ET) |
|---|---|---|---|---|---|---|
| 道瓊斯 | 49,520.78 | -441.73 | -0.88% | 指數無盤後報價 | — | Dec 31 04:30PM EST |
| 標普500 | 7,265.61 | -65.83 | -0.90% | 指數無盤後報價 | — | Dec 31 04:30PM EST |
| 納斯達克 | 24,493.17 | -236.65 | -0.96% | 指數無盤後報價 | — | Dec 31 05:16PM EST |
| NVDA | 134.85 | -1.82 | -1.33% | 134.37 | -0.36% | Dec 31 07:47PM EST |
| AAPL | 337.33 | -2.65 | -0.78% | 336.95 | -0.11% | Dec 31 07:47PM EST |
| MSFT | 457.31 | -4.86 | -1.05% | 456.70 | -0.13% | Dec 31 07:47PM EST |
| GOOGL | 281.25 | -0.80 | -0.28% | 280.51 | -0.26% | Dec 31 07:46PM EST |
| AMZN | 270.02 | -1.82 | -0.67% | 269.82 | -0.07% | Dec 31 07:46PM EST |
| META | 703.13 | -2.06 | -0.29% | 701.35 | -0.25% | Dec 31 07:46PM EST |
| TSLA | 389.99 | 2.45 | +0.63% | 389.61 | -0.10% | Dec 31 07:47PM EST |
| 板塊:科技 | 162.99 | -2.26 | -1.37% | 163.00 | +0.00% | Dec 31 07:42PM EST |
| 板塊:金融 | 54.90 | -0.53 | -0.96% | 54.90 | +0.00% | Dec 31 07:43PM EST |
| 板塊:能源 | 62.74 | 0.07 | +0.11% | 62.90 | +0.26% | Dec 31 07:46PM EST |
| 板塊:可選消費 | 116.83 | -0.85 | -0.72% | 117.02 | +0.16% | Dec 31 07:47PM EST |
| 板塊:工業 | 165.39 | -2.50 | -1.49% | 164.89 | -0.30% | Dec 31 07:30PM EST |
| 板塊:必需消費 | 87.88 | -0.22 | -0.25% | 87.83 | -0.06% | Dec 31 07:38PM EST |
| 板塊:公用事業 | 42.62 | -0.38 | -0.88% | 42.58 | -0.09% | Dec 31 07:39PM EST |
| 板塊:醫療保健 | 179.66 | -1.04 | -0.58% | 179.63 | -0.02% | Dec 31 07:35PM EST |
| 板塊:材料 | 48.92 | -0.21 | -0.43% | 49.08 | +0.32% | Dec 31 07:30PM EST |
| **標普500期貨（ES）**（連續報價，覆蓋盤后與亞洲時段） | 7,303.28 | -88.22 | -1.19% | 不適用（本身就是連續價） | — | 2027-01-01 05:59:58（北京時間） |
| **納指100期貨（NQ）**（連續報價，覆蓋盤后與亞洲時段） | 27,452.64 | -366.61 | -1.32% | 不適用（本身就是連續價） | — | 2027-01-01 05:59:57（北京時間） |
| **道瓊斯期貨（YM）**（連續報價，覆蓋盤后與亞洲時段） | 49,715.52 | -599.48 | -1.19% | 不適用（本身就是連續價） | — | 2027-01-01 05:59:58（北京時間） |
| **VIX 期貨（VX）**（連續報價，覆蓋盤后與亞洲時段） | 19.19 | 0.74 | +4.01% | 不適用（本身就是連續價） | — | 2027-01-01 05:59:59（北京時間） |
| **富時A50期貨（A50）**（連續報價，覆蓋盤后與亞洲時段） | 12,824.20 | -50.80 | -0.39% | 不適用（本身就是連續價） | — | 2027-01-01 05:14:58（北京時間） |

> 比較口徑：期指（ES/NQ/YM）報的是**期貨点位**，與同名現貨指數点位不同（NQ=納指100 E-mini，不是納斯達克綜合指數 IXIC；本表 IXIC 與 NQ 相差数千点属正常），两者只能比**涨跌幅方向**，不能比点位高低。

> AH 列時間戳分布：after_hours=23；after_hours 為**上一交易日 ET 16:00–20:00 的盤後終值**，可作隔夜指向（若美股今日尚未收市，今日盤後要等明早才有）。
<!-- PROGRAM-BLOCK-END -->

**結論：三大指數收跌 0.9% 左右，科技（-1.37%）、工業（-1.49%）領跌；盤後巨七多數微跌，標普/納指期貨現跌 1.2%/1.3%，VIX 期貨升 4.0%，A50 期貨跌 0.39%，傳導港股開盤偏軟。**  
關鍵支撐：指數收盤（dji pct -0.88, spx -0.90, ixic -0.96）、板塊表現（科技 pct -1.37, 工業 pct -1.49）、期指向（ES pct -1.19, NQ pct -1.32, VIX期貨 pct 4.01, A50 pct -0.39）、盤後狀態（ah_status=pre_session, us_phase=us_afterhours 進行中快照）。

## 4. 夜期與期指

### 期貨/夜期影響（可能性最高嘅結論）

- 四象限：**價升OI減（空頭回補）**——漲勢靠平倉推動、無新錢——漲勢不可持續（20日超額 -0.22%）
- 殺倉事件：今日冇（殺倉/吸收信号只喺殺倉日有意義）
- 槓桿情緒：恒指期貨總 OI 141,818 張（日 -15,211 張）
- 沽空情緒：全市場沽空比率 22.93% vs 20日中位 20.38%（中性帶）

> 口徑：四象限/假買盤/殺倉見用戶實測報告；結論係概率標籤、唔係方向預測。

<!-- PROGRAM-BLOCK-BEGIN 以下内容由程式產生，數字以此為準 -->
| 項目 | 數值 |
|---|---|
| 恒指期貨最新 | 22,802.10（35.10 / +0.15%） |
| 期貨數據時點 | 2026-12-31 12:30:00 |
| 恒指現貨收盤 | 22,773.48（+0.22%，as_of 2026-12-31） |
| 期現基差 | +28.62 點（標記 suspect，僅供參考） |
| 持倉量(OI) | 主連持倉量 127,954 張（已結算日 2026-12-31；1473 個交易日歷史，2021-03-12 起）；1 日 +1,516／5 日 +102,723／20 日 -6,657 張；歷史分位 63.0% |

> 持倉量口徑：新浪**主連拼接**日線（非港交所分月合約），`position` 欄 2021-03-12 起先有值；最新 127,954 張喺自身歷史（1,383–218,072 張）嘅 63.0% 分位（⚠️ 分位喺**拼接序列**上計，受換月影響，只作粗參考）；5 日持倉 × 5 日價格象限＝**升市增倉**。⚠️ 換月會造成人造跳變，單日 |ΔOI|>25% 已標記。回測結論：持倉量加減倉回測（新浪主連 2021-03-12 起，1,398 個交易日）：ΔOI1／ΔOI5／ΔOI20 對 1／7／20／60 日前瞻收益 Spearman IC 全部 |IC| ≤ 0.035、五分位唔單調 → 冇可用邊際。持倉量變化只當**倉位狀態描述**，唔准當方向訊號。
<!-- PROGRAM-BLOCK-END -->

**結論：夜期收 22,802，較現貨 22,773 升水 29 點（基差可疑），但基差較前日收窄 47 點顯示升水回落；恒指期貨主連 OI 12.8 萬張（日增 1,516），五日增 10.3 萬張，價升 OI 減（空頭回補），漲勢動能不足。**  
關鍵支撐：夜期收盤（futures.futures.last 22802.1）、現貨收盤（hsi_cash.last 22773.48）、基差（basis 28.62, basis_suspect true）、基差變化（night_basis_chg -46.87）、OI 變化（oi.oi 127954, oi.d1 1516, oi.d5 102723）、四象限（hsi_chip.quad 價升OI減）。

## 5. 港股 ADR 表現

**程式口徑（以此為準）：7 隻 ADR 中 4 升 / 2 跌 / 1 平**；升幅最大 美團-W +1.94%，跌幅最大 網易-S -0.29%

<!-- PROGRAM-BLOCK-BEGIN 以下内容由程式產生，數字以此為準 -->
| 股票 | ADR隔夜漲跌幅 | ADR現價(USD) | ADS:普通股 | 折算(HKD/普通股) | 折溢價(常規盤) | ADR盤後(USD) | 盤後折算 | 盤後折溢價 | 港股參考收(HKD)(來源) |
|---|---|---|---|---|---|---|---|---|---|
| 騰訊控股 | —（收盤定價，無盤後成交） | 44.50 | 1:1 | 349.02 | -0.45% | OTC ADR，無正式盤後時段，故僅有正式盤折溢價 | — | — | 350.60（tencent_daily_k[2026-12-31]） |
| 阿里巴巴-W | +0.75% | 82.19 | 1:8 | 80.58 | -1.01% | 81.92 | 80.31 | -1.33% | 81.40（tencent_daily_k[2026-12-31]） |
| 美團-W | +1.94% | 17.80 | 1:2 | 69.80 | -0.35% | OTC ADR，無正式盤後時段，故僅有正式盤折溢價 | — | — | 70.05（tencent_daily_k[2026-12-31]） |
| 京東集團-SW | +0.49% | 26.67 | 1:2 | 104.59 | -0.58% | 26.64 | 104.47 | -0.69% | 105.20（tencent_daily_k[2026-12-31]） |
| 百度集團-SW | -0.17% | 58.01 | 1:8 | 56.87 | +0.13% | 57.98 | 56.84 | +0.08% | 56.80（tencent_daily_k[2026-12-31]） |
| 網易-S | -0.29% | 110.09 | 1:5 | 172.69 | -0.70% | 110.09 | 172.69 | -0.70% | 173.90（tencent_daily_k[2026-12-31]） |
| 拼多多 | +0.53% | 暫缺 | 1:4 | 暫缺 | — | — | — | — | 無港股對標 |

> **兩個百分比唔同義**：「ADR隔夜漲跌幅」＝ADR 自己嘅漲跌（第 2 列）；「折溢價」＝折算價相對港股收市嘅溢價/折價（負數＝折價），**唔係跌幅**，兩者唔准混用。
> USDHKD = 7.8431（08:46:50，中間價口徑）；折算價 = ADR(USD) × USDHKD ÷ (ADS:普通股比率)，比率随拆股變化（騰訊1:1、阿里1:8、美團1:2、京東1:2、百度1:8、網易1:5），拆合股後需核對 config.ADR_MAP.ratio。拼多多無港股對標，僅作中概代理，不計折溢價。
<!-- PROGRAM-BLOCK-END -->

騰訊平盤折價 -0.45%，阿里升 0.75% 但盤後折價擴至 -1.33%，美團升 1.94% 折價 -0.35%，京東升 0.49% 盤後折價 -0.69%，百度跌 0.17% 轉溢價 +0.08%，網易跌 0.29% 折價 -0.70%。**  
關鍵支撐：ADR 隔夜漲跌（adr[*].adr.pct）、常規盤折溢價（discount_pct）、盤後折溢價（discount_pct_ah）；均值（adr_discount_mean -0.493, adr_discount_ah_mean -0.66）。注意：pct 與 discount_pct 定義不同，OTC ADR（TCEHY/MPNGY）無盤後報價。

## 6. 宏觀利率與匯率

**結論：美債 10Y-3M 息差 +89.3bp 維持正斜率（無倒掛），2Y 缺失無法判 2s10s；美元指數 107.45，WTI 升 5.7% 至 80.74，黃金升 1.6% 至 3,590，VIX 現貨 17.69（升 5.2%），風險偏好回落。**  
關鍵支撐：利率曲線（y10 5.20, y3m 4.31, spread_10y3m_bp 89.3, can_judge_2s10s false）、美元指數（dxy.last 107.45）、大宗商品（WTI pct 5.74, 金 pct 1.6）、VIX（vix.last 17.69, vix.pct 5.17）。VHSI 暫缺，人民幣匯率未提供。

## 7. 資金流向與持倉結構

**程式口徑（以此為準）：最近 5 個已結算交易日（2026-12-24 → 2026-12-31）3 日淨流入 / 2 日淨流出，合計 +114.66 億；最新連續 2 日淨流入**

<!-- PROGRAM-BLOCK-BEGIN 以下内容由程式產生，數字以此為準 -->
| 交易日 | 滬港股通 | 深港股通 | 合計 | 恒指漲跌 |
|---|---|---|---|---|
| 2026-12-17 | 32.44 | -10.09 | 22.35 | -0.38% |
| 2026-12-18 | -63.08 | -63.41 | -126.49 | +0.61% |
| 2026-12-21 | 14.79 | -1.28 | 13.51 | +0.95% |
| 2026-12-22 | 22.98 | -37.07 | -14.08 | +0.07% |
| 2026-12-23 | -26.61 | 7.38 | -19.23 | +1.63% |
| 2026-12-24 | 8.93 | -2.29 | 6.64 | +0.46% |
| 2026-12-28 | 16.13 | -20.16 | -4.03 | -1.38% |
| 2026-12-29 | 0.02 | -24.22 | -24.21 | +0.50% |
| 2026-12-30 | -0.54 | 18.86 | 18.32 | +1.01% |
| 2026-12-31 | 58.86 | 59.08 | 117.94 | +0.22% |

> 口徑：億元人民幣（東財 datacenter 淨買入口徑，百萬元÷100）（幣種未逐一核實，見 README 已知限制）；源：eastmoney_datacenter_RPT_MUTUAL_DEAL_HISTORY；本表與下方南向圖**同一窗口**（近 10 個交易日）。

| 股票（代碼） | 全體參與者合計淨變動(股) | 佔上期合計% | 備註 |
|---|---|---|---|
| 00700 騰訊控股 | +3,627,989 | +0.05% | 前 29 大參與者合計（非全部參與者） |
| 09988 阿里巴巴-W | +18,185,887 | +0.11% | 前 29 大參與者合計（非全部參與者） |
| 00941 中國移動 | +347,225 | +0.01% | 前 30 大參與者合計（非全部參與者） |
| 00005 滙豐控股 | +8,633,242 | +0.14% | 前 30 大參與者合計（非全部參與者） |
| 02800 盈富基金 | -236,126,495 | -4.64% | 前 29 大參與者合計（非全部參與者） |
| 07300 南方一倍放空恒生指數 | +828,000 | +3.85% | 前 28 大參與者合計（非全部參與者） |

| 股票 | 參與者（ID） | 持股(股) | 增減(股) | 該參與者變動% | 佔CCASS總持股 |
|---|---|---|---|---|---|
| 00700 騰訊控股 | CITIBANK N.A.（C00010）｜花旗（代客通道） | 602,804,886 | +7,645,724 | +1.28% | 8.5437 |
| 00700 騰訊控股 | BNP PARIBAS（C00093） | 87,021,173 | +4,250,151 | +5.13% | 1.2334 |
| 00700 騰訊控股 | MERRILL LYNCH FAR EAST LTD（B01224） | 11,107,732 | -4,220,615 | -27.54% | 0.1574 |
| 00700 騰訊控股 | CHINA SECURITIES DEPOSITORY AND CLEARING（A00003）｜中國結算（港股通·滬通道） | 629,304,860 | -4,039,232 | -0.64% | 8.9192 |
| 09988 阿里巴巴-W | THE HONGKONG AND SHANGHAI BANKING（C00019）｜匯豐（代客通道） | 6,646,548,247 | +37,089,468 | +0.56% | 40.3492 |
| 09988 阿里巴巴-W | CITIBANK N.A.（C00010）｜花旗（代客通道） | 4,086,387,273 | -12,042,286 | -0.29% | 24.8072 |
| 09988 阿里巴巴-W | CHINA SECURITIES DEPOSITORY AND CLEARING（A00004）｜中國結算（港股通·深通道） | 924,371,785 | -9,896,000 | -1.06% | 5.6116 |
| 09988 阿里巴巴-W | BNP PARIBAS（C00093） | 197,359,641 | -6,013,640 | -2.96% | 1.1981 |
| 00941 中國移動 | THE HONGKONG AND SHANGHAI BANKING（C00019）｜匯豐（代客通道） | 742,119,130 | -10,061,968 | -1.34% | 13.1243 |
| 00941 中國移動 | BNP PARIBAS（C00093） | 78,340,076 | +6,607,806 | +9.21% | 1.3854 |
| 00941 中國移動 | INTERACTIVE BROKERS HONG KONG LTD（B01590） | 37,971,279 | +3,854,403 | +11.30% | 0.6715 |
| 00941 中國移動 | BRIGHT SMART SECURITIES INTERNATIONAL（B01668） | 15,127,297 | -2,165,500 | -12.52% | 0.2675 |
| 00005 滙豐控股 | CHINA SECURITIES DEPOSITORY AND CLEARING（A00003）｜中國結算（港股通·滬通道） | 1,453,214,190 | +15,715,600 | +1.09% | 22.7766 |
| 00005 滙豐控股 | THE HONGKONG AND SHANGHAI BANKING（C00019）｜匯豐（代客通道） | 1,691,768,462 | -8,982,709 | -0.53% | 26.5155 |
| 00005 滙豐控股 | CITIBANK N.A.（C00010）｜花旗（代客通道） | 369,120,995 | -5,697,735 | -1.52% | 5.7853 |
| 00005 滙豐控股 | CHINA SECURITIES DEPOSITORY AND CLEARING（A00004）｜中國結算（港股通·深通道） | 95,136,765 | +3,952,000 | +4.33% | 1.4911 |
| 02800 盈富基金 | CHINA SECURITIES DEPOSITORY AND CLEARING（A00003）｜中國結算（港股通·滬通道） | 75,101,500 | -211,223,500 | -73.77% | 1.4318 |
| 02800 盈富基金 | INTERACTIVE BROKERS HONG KONG LTD（B01590） | 45,856,244 | -35,137,492 | -43.38% | 0.8742 |
| 02800 盈富基金 | BNP PARIBAS（C00093） | 308,135,264 | +24,394,546 | +8.60% | 5.8745 |
| 02800 盈富基金 | UBS SECURITIES HONG KONG LTD（B01161）｜UBS | 125,670,231 | +23,124,407 | +22.55% | 2.3958 |
| 07300 南方一倍放空恒生指數 | ABN AMRO CLEARING BANK N.V.（C00113） | 7,171,500 | +976,900 | +15.77% | 30.1197 |
| 07300 南方一倍放空恒生指數 | CITIBANK N.A.（C00010）｜花旗（代客通道） | 1,119,781 | -209,300 | -15.75% | 4.7030 |
| 07300 南方一倍放空恒生指數 | HANG SENG SECURITIES LTD（B01284） | 784,000 | -72,400 | -8.45% | 3.2927 |
| 07300 南方一倍放空恒生指數 | BRIGHT SMART SECURITIES INTERNATIONAL（B01668） | 696,400 | +36,900 | +5.59% | 2.9248 |

> 差分區間：2026-12-21 → 2026-12-31；**口徑**：上表＝整隻股票（前 N 大參與者合計）淨變動；下表「該參與者變動%」＝單一席位自己持股嘅變動百分比（席位規模細就會出現 -50% 之類），**唔係整隻股票嘅淨流出比例，亦唔係佔總持股比例**——講股票層要用上表。
> 術語口徑：`A00003/A00004` 均為中國證券登記結算（CSDC），分別是**港股通滬/深兩條結算通道**的托管记录，代表内地投资者经港股通（南向）持有的股份，**不是「北向」**；同一股票出现两行 CSDC 属正常。正文引用增减持时必须带 ID，避免与同名行混淆。
<!-- PROGRAM-BLOCK-END -->

**結論：南向資金 12 月 31 日大幅淨流入 117.9 億（滬港通 +58.9、深港通 +59.1），連續兩日流入，五日累計 +114.7 億；CCASS 核心權重股顯著變動：盈富基金 (02800) 獲 A00003 減持 2.1 億股（-73.8%）、互動券商減持 3,514 萬股，騰訊 (00700) 獲花旗增持 765 萬股，阿里 (09988) 滙豐增持 3,709 萬股，中國移動（00941） 獲 BNP 增持 661 萬股，滙豐 (00005) 獲 A00003 增持 1,572 萬股。**  
關鍵支撐：南向最新（southbound.latest.total 117.94, sh2hk 58.86, sz2hk 59.08, south_5d_sum 114.66）、CCASS 差分（ccass_diff.moved.02800 A00003 delta_pct -73.771, 00700 C00010 delta 7645724, 09988 C00019 delta 37089468, 00941 C00093 delta 6607806, 00005 A00003 delta 15715600）。

## 8. 風險提示

  
2. 牛熊街貨熊佔優且上方重貨帶 22,900 僅 176 點，若反彈上破易誘發殺熊加速上行，方向性風險雙向。  
3. 恒指期貨「價升 OI 減」結構未改，若現貨缺乏新增倉支撐，反彈高度或受限。

---



## 附錄：散戶反指勝率（与散户拥挤方向相反）

已評估 **26 條**散户单边拥挤信号（另有 1 條待评估、7 條因方向分歧记为中性不下注）：**与散户反向**胜率 17/26 = 65.4%；顺散户方向胜率 9/26 = 34.6%（两者互补，若反指胜率明显>50%，说明散户拥挤方向是反向指标）

分方向看（样本小时仅记录）：散户偏多：反指命中 10/14（71.4%）；散户偏空：反指命中 7/12（58.3%）

> 口徑：散户方向由**代理投票**得出——① 牛熊證街貨占比（与模块 7 同口径；含发行商对冲、T+1）② 南向港股通（纯度中等，研报称反向价值集中在买端）③ 杠反 ETF 份額變化（份额差分就绪后才计入正式票，在此之前只用成交额放量做观察提示）。**≥2 张正式票同向**才记一个方向，否则中性、不下注、不进胜率样本。命中 = 目标交易日恒指收盘相对前收朝**散户方向的反面**变动。样本量小时只能当记录，不能当策略。（用戶要求只作總結：逐日記錄表已移除，記錄仍留在 state 入面。）

---

<details><summary>模型思考過程（推理鏈，可展開）</summary>

```
The user wants a Hong Kong pre-market briefing based on the provided market data. I need to follow the strict structure and rules outlined in the prompt.

Key constraints:
1.  **Structure**: Exactly 8 modules with specific titles (## 1. 牛熊證街貨分布分析, ## 2. 期權與大戶持倉, ## 3. 隔夜美股盤後分析, ## 4. 夜期與期指, ## 5. 港股 ADR 表現, ## 6. 宏觀利率與匯率, ## 7. 資金流向與持倉結構, ## 8. 風險提示).
2.  **Opening**: One "今日開盤總判斷" at the very beginning.
3.  **Style**: Conclusion first, then key data support. Professional, concise, Traditional Chinese.
4.  **Data Usage**: Only use provided data. No fabrication. Reference numbers by value and field name in parentheses. Do not repeat table numbers.
5.  **Gates**: Check `gates` object.
    - `ccass_sig`: true -> Module 7 normal.
    - `night_sig`: true -> Module 4 normal.
    - `retail_sig`: true -> Retail appendix allowed (but prompt says "唔寫散戶反指附錄" if false, here true, but main briefing shouldn't include appendix anyway).
6.  **Specific Module Rules**:
    - Module 1: CBBC street distribution. Use `cbbc_street` data. Status `ok`. Date 2026-12-31. Ratio Bull 42.7% : Bear 57.3%. Heavy bands: Bull 22200-22299 (576.5), Bear 22900-22999 (695.2). Spot 22773.48. Distances: Bull heavy -524 pts, Bear heavy +176 pts. 6-day trend: Bull up 18.8%, Bear down -8.8%.
    - Module 2: Options & Large Holders. Use `options_pos`. IV skew, participant OI. HSI ATM IV 17.66 (rank 22.3%), Skew 2.52. Participant Long OI 154,264 (+18.9%), Short OI 151,448 (+18.6%), Net +2,816 (+723). Quadrant: 跌市增倉 (Price down, OI up). Spot -5.19% over week. Verdicts: No edge from OI changes or IV/Skew.
    - Module 3: Overnight US. US indices down ~0.9-1.0%. Megacaps mostly down. Futures (ES, NQ, YM) down ~1.2-1.3%. VIX futures up 4%. A50 futures down 0.39%. AH status: `pre_session` (US after-hours ongoing, but data seems to be from Dec 31 regular close? Wait, `timing.ah_status` is `pre_session`, `us_phase` is `us_afterhours`. `us_market.indices` show `regular_close` values for Dec 31. `us_afterhours` shows after-hours moves mostly slightly negative/flat. `us_futures` show significant drops. Target date 2027-01-01.
    - Module 4: Night Futures. `futures` data: HSI Futures last 22802.1 (date 2026-12-31 12:30), HSI Cash 22773.48. Basis +28.62 (suspect). `night_basis_chg` -46.87. `night_sig` true. Need to interpret basis change and direction.
    - Module 5: ADR. `adr` rows. TCEHY (0700) pct 0.0%, discount -0.45%. BABA (9988) pct +0.75%, discount -1.01% (AH -1.33%). MPNGY (3690) pct +1.94%, discount -0.35%. JD (9618) pct +0.49%, discount -0.58% (AH -0.69%). BIDU (9888) pct -0.17%, discount +0.13% (AH +0.08%). NTES (9999) pct -0.29%, discount -0.70%. PDD pct +0.53%, no HK ref. Mean discount regular -0.49%, AH -0.66%.
    - Module 6: Macro/Rates. `rates_assets`. 10Y 5.20%, 3M 4.31%, Spread +89.3bp (Normal, not inverted). DXY 107.45. WTI 80.74 (+5.74%). Gold 3590 (+1.6%). VIX 17.69 (+5.17%). 2Y missing.
    - Module 7: Flow/CCASS. `southbound` latest (2026-12-31): Total +117.94bn RMB (Sh +58.86, Sz +59.08). 5-day sum +114.66. Streak 2 days inflow. `ccass_diff` status ok. Moved data for 6 stocks. `ccass_max_pct` 73.77% (02800 A00003 delta_pct). Need to summarize net flow direction and CCASS changes without listing every participant.
    - Module 8: Risks. Max 3 bullets.

**Opening Judgement (今日開盤總判斷)**:
- US futures down sharply (~1.2-1.3%), VIX up.
- ADR discounts slightly wider in AH (-0.66% vs -0.49% regular).
- Night futures (HSI) at 22802 vs Cash 22773, basis +28 but suspect. Night basis change -46.87 (basis narrowing/coming down?).
- CBBC: Bear heavy band closer (176 pts) vs Bull heavy (524 pts). Bear street dominance (57.3%).
- Southbound strong inflow (+118bn).
- Derived: Implied gap +28.6 pts (higher open). Oscillation score 3 (choppy). Reversal risk 3. Box 22644-22903.
- Structure: 跌市增倉 (Price down OI up) for options? Wait `hsi_chip.quad` is "價升OI減（空頭回補）" for futures. `options_pos.analysis.participant.quadrant` is "跌市增倉".
- Verdict: Likely **low open / gap down** due to US futures weakness, but strong southbound and CBBC bear heavy band nearby (upside trigger) create tug-of-war. Derived `implied_gap_pts` is +28.6 (implies higher open?), but US futures are down heavily. Wait, `derived.open_bias.implied_gap_pts` is 28.6. `derived.open_bias.es_pct` -1.19, `nq_pct` -1.32. `implied_gap_note`: "夜期最新 vs 上一交易日現貨收盤＝盤前窗口的隱含跳空指向". Night futures last 22802.1 vs Cash 22773.48 = +28.6. So night session suggests slight gap up. But US futures *now* (pre-market) are down 1.2%. The `us_futures` data time is 05:59 (HK morning). The `futures` data time is 12:30 (previous day close). So the night session (HK evening) closed at 22802. Current GLOBEX (US pre-market) points lower. The `derived` calculation uses `es_pct` -1.19 etc. but `implied_gap_pts` is based on night futures vs cash. This is conflicting. I should highlight the divergence: Night session closed higher (basis +28), but current US pre-market futures point to a gap down. The `derived` box range 22644-22903. Oscillation score 3 suggests range-bound.

**Judgement**: **預計低開震盪，下行風險較大**。理由：美股期指盤前顯著下挫（ES -1.2%、NQ -1.3%），VIX 期貨升 4% 反映避險；ADR 盤後折價擴大至 -0.66%；夜期雖收市貼水轉升水但基差可疑且基差變化 -47 點顯示升水回落；牛熊街貨熊佔優（57.3%）且上方重貨帶 22900 僅 176 點，上破易殺熊但需動能；南向資金連續兩日流入（+118 億）提供下方支撐。區間參考 22,644–22,903。

Now drafting modules.

**Module 1: 牛熊證街貨分布分析**
- Conclusion: 熊證佔比 57.3% 佔優，上方重貨帶 22900-22999（695.2 張）距現貨 22773 僅 176 點，下方牛證重貨 22200-22299（576.5 張）距離 524 點。六日趨勢：牛證增 18.8%、熊證減 8.8%，樂觀情緒升溫。
- Support: Ratio (bull_share_pct 42.7, bear_share_pct 57.3), heavy bands (bull_heavy.band, bear_heavy.band), distances (dist_to_bull_heavy_pts 524, dist_to_bear_heavy_pts 176), 6d trends (bull_6d_net_pct 18.8, bear_6d_net_pct -8.8). Date 2026-12-31.

**Module 2: 期權與大戶持倉**
- Conclusion: 恒指期權 ATM IV 17.66%（歷史 22 分位），Skew 2.52 點（四周 -0.73），隱含波動溢價 4.96 點。大戶持倉：長倉 15.4 萬張（+18.9%）、短倉 15.1 萬張（+18.6%），淨長增 723 張；現貨週跌 5.2%，屬「跌市增倉」，多空雙向加碼但無方向性邊際。回測顯示 OI 變化與 IV/Skew 均無統計顯著預測力。
- Support: HSI ATM (atm 17.6629, atm_rank 22.3, iv_minus_rv 4.96), Skew (skew 2.52, skew_chg_4w -0.73), Participant OI (long_last 154264, long_chg_pct 18.9, short_last 151448, short_chg_pct 18.6, net_chg 723), Quadrant (跌市增倉), Verdicts (verdicts text).

**Module 3: 隔夜美股盤後分析**
- Conclusion: 三大指數收跌 0.9% 左右，科技、工業領跌；盤後巨七多數微跌，標普/納指期貨現跌 1.2%/1.3%，VIX 期貨升 4%，A50 期貨跌 0.4%，傳導港股開盤偏軟。
- Support: Indices (dji pct -0.88, spx -0.90, ixic -0.96), Sectors (科技 -1.37, 工業 -1.49), Futures (ES pct -1.19, NQ -1.32, VIX +4.01, A50 -0.39), AH status (pre_session, us_afterhours ongoing).

**Module 4: 夜期與期指**
- Conclusion: 夜期收 22,802，較現貨 22,773 升水 29 點（基差可疑），但基差較前日收窄 47 點，顯示升水回落；恒指期貨主連 OI 12.8 萬張（+1,516），五日增 10.3 萬張，價升 OI 減（空頭回補），漲勢動能不足。
- Support: Futures last 22802.1, Cash 22773.48, Basis 28.62 (basis_suspect true), Night basis chg -46.87, OI 127954 (d1 1516, d5 102723), Quad (價升OI減).

**Module 5: 港股 ADR 表現**
- Conclusion: 七隻 ADR 常規盤平均折價 -0.49%，盤後擴大至 -0.66%（四隻同口徑）；騰訊平盤折價 -0.45%，阿里升 0.75% 但盤後折價擴至 -1.33%，美團升 1.94% 折價 -0.35%，京東升 0.49% 盤後折價 -0.69%，百度跌 0.17% 轉溢價 +0.08%，網易跌 0.29% 折價 -0.70%。
- Support: ADR rows (pct, discount_pct, discount_pct_ah). Mean regular -0.493, AH -0.66.

**Module 6: 宏觀利率與匯率**
- Conclusion: 美債 10Y-3M 息差 +89.3bp 維持正斜率（無倒掛），2Y 缺失無法判 2s10s；美元指數 107.45，WTI 升 5.7% 至 80.74，黃金升 1.6% 至 3590，VIX 現貨 17.69（升 5.2%），風險偏好回落。
- Support: Rates (y10 5.20, y3m 4.31, spread_10y3m_bp 89.3), DXY 107.45, Commodities (WTI 80.74 pct 5.74, Gold 3590 pct 1.6), VIX 17.69 pct 5.17.

**Module 7: 資金流向與持倉結構**
- Conclusion: 南向資金 12 月 31 日大幅淨流入 117.9 億（滬港通 +58.9、深港通 +59.1），連續兩日流入，五日累計 +114.7 億；CCASS 核心權重股顯著變動：盈富基金 (02800) 獲 A00003 減持 2.1 億股（-73.8%）、互動券商減持 3514 萬股，騰訊 (00700) 獲花旗增持 765 萬股，阿里 (09988) 滙豐增持 3709 萬股，中移動 (00941) 獲 BNP 增持 661 萬股，滙豐 (00005) 獲 A00003 增持 1572 萬股。
- Support: Southbound (total 117.94, sh2hk 58.86, sz2hk 59.08, south_5d_sum 114.66), CCASS diff (moved for 02800 A00003 delta_pct -73.771, 00700 C00010 delta 7645724, 09988 C00019 delta 37089468, 00941 C00093 delta 6607806, 00005 A00003 delta 15715600). Note: `ccass_sig` true.

**Module 8: 風險提示**
1. 美股期指持續走軟若引發開盤缺口向下突破 22,644 箱體下沿，可能觸發技術性止損加速下行。
2. 牛熊街貨熊佔優且上方重貨帶 22,900 僅 176 點，若反彈上破易誘發殺熊加速上行，方向性風險雙向。
3. 恒指期貨「價升 OI 減」結構未改，若現貨缺乏新增倉支撐，反彈高度或受限。

Check constraints:
- No extra modules.
- Titles exact.
- Opening judgement once.
- No table replication.
- Numbers referenced with field names in parentheses.
- Traditional Chinese.
- Gates respected.
- Module 7 not listing every participant change individually (summarized key ones).
- ADR pct vs discount_pct distinguished.
- CBBC status ok, date noted.
- Options: No PCR, used Skew. Participant anonymity/weekly/HSI futures only noted implicitly by using provided data labels.
- Night futures: No invented numbers, used derived/provided.
- Risk: Max 3, one sentence each.

Let's write.
```

</details>
