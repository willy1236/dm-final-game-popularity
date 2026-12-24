# WEKA 分群與關聯規則補充實驗

使用組內提供的 2016–2023 年遊戲資料與既有研究設計。WEKA 版本為 3.8.6。以下為獨立補充實驗，保留原本 Python 研究結果。

## 1. K-Means 熱度分群

以 igdb_id 合併 games.csv 和 panel_monthly.csv。觀察發售當月至第九個月，共 10 個月。相對月份 0 為發售當月。完整樣本 1,381 款遊戲，其中 110 款在這 10 個月未上榜、620 款只上榜一次，直接歸入兩群。其餘 651 款進入 K-Means。

特徵共 20 欄，每月包含 in_top200 的 0/1，以及熱度強度 max(0, ln(Avg_viewers_share / rank200_viewers_share))；未上榜時將**此定義下的強度特徵**記為 0，實際觀看人數仍未知。特徵都未進一步做 min–max 正規化。

WEKA SimpleKMeans 設定為 K-means++ 初始化、EuclideanDistance（dontNormalize=True）、K=3、maxIterations=500、seed=1、preserveInstancesOrder=True。使用全部 651 筆訓練資料進行分群；未以分類準確率評估。

| K | 平均 ARI（10 個種子兩兩比較） | 最低 ARI | 最小 SSE |
|---:|---:|---:|---:|
| 2 | 0.9811 | 0.9596 | 4157.4345 |
| 3 | 0.9229 | 0.7963 | 3167.0933 |
| 4 | 0.8220 | 0.5947 | 2630.9848 |
| 5 | 0.5916 | 0.3634 | 2323.5648 |

沿用專案平均 ARI ≥ 0.9 的選群準則，K=3 為符合此條件的最大測試值。ARI 衡量分群一致性，不能單獨證明存在三種自然群。

| 群組 | 款數 | 在榜月數中位數 | 第 9 月上榜比例 |
|---|---:|---:|---:|
| 短暫上榜（Cluster 0） | 444 | 2 | 9.23% |
| 高占比常駐（Cluster 1） | 42 | 10 | 100% |
| 多月在榜（Cluster 2） | 165 | 9 | 66.06% |

K=3 的 seed=1 結果為 SSE 3167.093250、14 次迭代。WEKA 與原 Python 實作的短暫、多月群邊界可能有差異（原專案為 466、143、42 款），本報告以 WEKA 的 444、165、42 款結果為準。完整群別含兩個直接劃分群，見 weka_heat_groups.csv。

## 2. Apriori 關聯規則

使用全數 1,381 款遊戲，共 58 個屬性。56 個 IGDB 類型、題材、遊玩模式、視角特徵的存在值記為 yes，不存在標記為 ?，使其不形成「沒有某特徵」的項目。期待度 hypes 缺值當 0，切分為 low=0、medium=1–4、high≥5。heat_group 為五種類別之一，設為最後一欄。

Apriori 使用 class association rules（car=True）、classIndex=-1（最後一欄）、metricType=Confidence、minMetric=0.05、numRules=10000、delta=0.01，upperBoundMinSupport=1.0。調整最低支持度並比較結果。

| 最低支持度 | 規則數 | 高占比常駐群規則數 |
|---:|---:|---:|
| 2% | 2507 | 7 |
| 5% | 405 | 0 |

高占比常駐群僅 42 款（3.04%），因此 5% 支持度下不可能產生指向此群的規則。調低支持度和信賴度可以保留少數群規則，但需以共同筆數、信賴度和 Lift 共同判斷。

| 前件 → 後件 | 前件筆數 | 共同筆數 | Support | Confidence | Lift |
|---|---:|---:|---:|---:|---:|
| 多人＋合作 → 高占比常駐 | 538 | 31 | 2.24% | 5.76% | 1.89 |
| 多人 → 高占比常駐 | 794 | 42 | 3.04% | 5.29% | 1.74 |
| 冒險＋獨立＋低期待度（缺值當 0）→ 僅上榜一個月 | 109 | 75 | 5.43% | 68.81% | 1.53 |

Support = 共同筆數/1381；Confidence = 共同筆數/前件筆數；Lift = Confidence / 後件基準率。CSV 額外列出全部指標，由 WEKA 的前件、共同筆數與群別筆數計算。指標反映相關性，非因果關係；只有曾進過 Twitch 前 200 名且已整合進樣本的遊戲適用。缺值當 0 是一項探索假設，不能把 low 解讀為已確認的真實低期待度。

## 3. 檔案說明

- kmeans_k3_result.txt：WEKA 3.8.6 重跑 K=3 的輸出。
- weka_kmeans_stability.csv：K=2–5，每 K 10 個 seed 的穩定性摘要。
- weka_heat_groups.csv：1,381 款遊戲的群別。
- apriori_support2_result.txt：最低支持度 2% 的完整 WEKA 輸出。
- apriori_support5_result.txt：最低支持度 5% 的完整 WEKA 輸出。
- weka_apriori_rules.csv：2% 版本的規則、Support、Confidence、Lift 及是否達到精確 5% 支持度。

本資料夾不含原始資料或 API 憑證。使用本機保存的 twitch_heat_kmeans.arff、twitch_heat_apriori.arff 可在 WEKA 重新執行上述設定。
