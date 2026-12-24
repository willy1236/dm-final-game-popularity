# Weka 對照實驗

用 Weka 重做分群、關聯規則與分類，和 Python 的主要結果對照。主要結果與結論在 [docs/analysis.md](../../docs/analysis.md)。

| 資料夾 | 內容 | 對照的 Python 結果 |
|---|---|---|
| [prediction/](prediction/README.md) | J48、RandomForest、NaiveBayes、IBk 與類別不平衡處理 | `results/classification/` |
| [rules/](rules/README.md) | Apriori，期待度空值分兩種處理，支持度 2%，依信賴度列出規則 | `results/rules/` |
| [clustering_rules/](clustering_rules/README.md) | SimpleKMeans 熱度分群，以及用該分群結果做的 Apriori，支持度 2% 與 5% | `results/clustering/`、`results/rules/` |

## 重跑

先跑完前處理與 `scripts/04_mining/patterns.py`，再產生 Weka 的輸入檔：

```
uv run scripts/05_evaluation/export_weka_arff.py
uv run scripts/05_evaluation/export_weka_rules_arff.py
```

在 Weka 跑完 Apriori、把輸出存回 `rules/` 後，畫規則分布圖：

```
uv run scripts/05_evaluation/plot_weka_rules.py results/weka/rules/apriori_hypes_zero.txt
uv run scripts/05_evaluation/plot_weka_rules.py results/weka/rules/apriori_hypes_missing.txt
```

`clustering_rules/` 的 ARFF 輸入檔沒有收進 repo，設定寫在該資料夾的 README。

## 和 Python 結果比較時要注意

- 分類的測試集不同：Weka 是 2021-01 至 2023-12 發售的 430 款、46 個正例，Python 是 2021-01 至 2023-09 的 388 款、42 個正例。多出的 42 款在榜單截止時還沒滿 12 個月，第 4–12 月的在榜月數可能少算，標籤偏向負例。兩邊的特徵也不同，指標不能直接比高低。
- 分群的邊界不同：Weka 的短暫上榜、多月在榜、高占比常駐是 444、165、42 款，Python 是 466、143、42 款。`rules/` 用 Python 的分群，`clustering_rules/` 用 Weka 的分群，兩邊的規則數字不會完全相同。
