# GAPDH-EGFP 融合質體 Benchling 實作

中國醫藥大學 醫學檢驗生物技術學系｜分子生物學實作課教材（90 分鐘，in silico cloning）

**線上版：** https://chenyc0901.github.io/gapdh-egfp-benchling/

## 這是什麼

教學生用 Benchling 線上編輯器，把人類 GAPDH 的 CDS 以 in-frame 方式接到 pEGFP-N1 的 EGFP 上游，
做出 GAPDH-EGFP 融合蛋白表現質體，並畫出最終的 plasmid map。
頁內每一張截圖都來自實際操作過的 Benchling 專案。

## 章節

| 步驟 | 內容 |
|---|---|
| 成果 | 最終 5,715 bp 構築的環狀圖 |
| 原理 | 為什麼插在 EGFP 前面；N 端 vs C 端融合 |
| 1 | 建立 Benchling 專案 |
| 2 | 從 NCBI 找到 GAPDH CDS（NM_002046.7，CDS 77..1084）並匯入 |
| 3 | 匯入載體 pEGFP-N1（GenBank U55762，4,733 bp） |
| 4 | 分析 MCS、用四個條件篩出可用切位 |
| 5 | Reading frame：去 stop codon、補 Kozak、接點補框 |
| 6 | 兩條組裝路線（分頁切換）：限制酶 + Ligation／Gibson |
| 7 | 驗證融合接點與最終 map |
| 排解 | 常見錯誤與修法 |

## 關鍵數字

- GAPDH CDS 1,008 bp（335 aa + stop）→ 去 stop 後 1,005 bp
- 載體 pEGFP-N1 4,733 bp；EcoRI 切點 630、AgeI 切點 666
- 雙切後骨架 4,696 bp ＋ insert 1,019 bp ＝ **5,715 bp**
- 接點 15 bp（3 的倍數）→ GAPDH…Ser-Lys-Glu ‑ Ala-Pro-Val-Ala-Thr ‑ Met-Val-Ser-Lys…（EGFP）

## 資料來源

- GenBank U55762（pEGFP-N1 完整序列）
- NCBI RefSeq NM_002046.7（人類 GAPDH mRNA）
- Clontech pEGFP-N1 Vector Information（PT3027-5）
- 切點位置與片段長度為 Benchling Digests 工具的實際輸出
