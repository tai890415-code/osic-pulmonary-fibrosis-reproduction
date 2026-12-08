# 肺纖維化肺功能惡化預測：重現 Kaggle 第一名解法與驗證方法分析

**Reproducing and Analyzing the 1st-Place Solution of the Kaggle OSIC Pulmonary Fibrosis Progression Competition**

---

## 摘要

本專題以 Kaggle「OSIC Pulmonary Fibrosis Progression」競賽資料（176 位肺纖維化病人的縱貫性肺功能資料與胸部 CT），重現競賽第一名解法，並以呼吸治療的臨床知識分析資料與程式。主要發現：

1. **簡單、可解釋的模型即接近第一名**：僅含 3 個參數的線性基線模型，private score 為 −6.8614，與第一名（−6.8305）差距 0.031；拆解實驗顯示，單獨使用 CT 影像的模型（−6.8679）未優於線性基線。
2. **資訊洩漏會導致選錯模型，但模擬真實情境的驗證可以偵測**：以各週 FVC %predicted 作為特徵時，驗證與 public 分數皆較佳，但隱藏測試集分數下降 0.18；改用模擬真實預測情境的分組交叉驗證，可在不使用測試資料的情況下偵測出此洩漏。
3. **小樣本下，單次結果的小差異可能只是隨機變異**：本專題提出的臨床特徵在單次測試中提升 0.019，但經分組交叉驗證與多隨機種子確認，並無穩定改善；同一模型重新訓練，分數即可相差 0.0185。

## Abstract

Using the Kaggle OSIC Pulmonary Fibrosis Progression dataset (176 patients with longitudinal spirometry and chest CT), I reproduced the 1st-place solution (private score −6.8308 vs. the original −6.8305) and analyzed it from a respiratory therapist's perspective. Key findings: (1) an interpretable 3-parameter linear baseline came within 0.031 of the winning solution, and a CT-only model did not outperform it; (2) using per-visit FVC %predicted caused target leakage that improved validation and public scores but degraded the hidden test score by 0.18, and a grouped cross-validation that mimics real prediction conditions detected this leakage without using test data; (3) a clinically motivated feature improved one test score by 0.019, but grouped cross-validation across multiple seeds showed no consistent improvement, illustrating how small differences in small datasets can be random variation.

---

## 研究動機

身為呼吸治療師，我在臨床上照顧過許多肺纖維化病人：有些人病程長期穩定，有些人快速惡化；有些人長期依賴非侵襲性正壓呼吸器，也有人因急性惡化而插管治療。肺纖維化的成因多元、進展速度差異很大，臨床上往往要等到症狀出現才介入處置。如果能從病人早期的資料預測個別病程，就有機會更早做出處置與規劃。

我目前的研究興趣是臨床預警系統，研究計畫題目為「術前 BODE 指數對肺移植後拔管失敗之預測價值」。為了學習如何以資料與程式找出合適的預測模型，並培養資訊分析的思考方式，我在程式初學階段，選擇重現此競賽的第一名解法，並嘗試以臨床知識加以分析與改進。

---

## 任務與資料

- **任務**：根據病人**第一次回診**的 FVC、FVC %predicted、年齡、性別、抽菸狀態與胸部 CT，預測其後每一週的 FVC，並同時給出預測的不確定度（Confidence）。
- **評分**：修正版 Laplace Log Likelihood，僅計算每位測試病人最後 3 次回診；分數為負值，越接近 0 越好。過度自信（Confidence 太小）比過度保守懲罰更重，最佳 Confidence 約為實際誤差的 √2 倍。
- **資料**：訓練資料 176 位病人（男性 139、女性 37，平均年齡 67.3 ± 7.1 歲；已戒菸 118、從不抽菸 49、目前抽菸 9），每人 6～10 次回診。
- 依 Kaggle 競賽規則，本 repo **不包含原始資料**，請至 [競賽頁面](https://www.kaggle.com/c/osic-pulmonary-fibrosis-progression) 取得。

---

## 方法與發現

### 1. 探索性資料分析

- 個別病人的 FVC 整體下降，但測量間波動明顯，反映 FVC 為需受試者配合的檢查，也可能有急性惡化事件，說明此任務需要同時預測不確定度。
- 以 FVC ÷ %predicted × 100 反推的**預測 FVC**，在同一病人所有回診中完全一致（標準差 ≈ 0），表示 %predicted 隱含一個病人固定的參考值，間接反映 train.csv 未提供的**身高**。
- 預測 FVC 與 FVC 變化斜率的相關性很弱（r = −0.10），第一次回診 %predicted 亦然（r = 0.06）；但散佈圖提示，預測 FVC 較高的病人，其下降速度的個體差異較大（變異數不同質）。

### 2. 線性基線模型

- 預測 FVC = 第一次回診 FVC + k × 經過週數，k 為 176 位病人 FVC 斜率的**中位數**（−3.91 mL/週）。
- Confidence = 230 + 1.5 × |經過週數|（以網格搜尋決定）。
- 僅 3 個參數，private score **−6.8614**。

### 3. 重現第一名解法與程式碼審查

第一名解法為兩個模型的加權平均：**EfficientNet-B5（45%）**，以 CT 切片與基本資料預測每位病人的 FVC 下降斜率；以及 **Quantile Regression 神經網路（55%）**，僅用表格資料預測第 20、50、80 百分位。

程式碼審查發現：

| 問題 | 說明 |
|---|---|
| 資訊洩漏（原始公開程式） | 訓練時使用**各週當下**的 %predicted，但預測時只能取得**第一次回診**的 %predicted；第一名已將此特徵移除 |
| 性別編碼錯誤 | 程式比對小寫 `'male'`，資料實為 `'Male'`，導致所有病人被編碼為女性，EfficientNet 未使用到性別資訊 |
| 不確定度公式的單位問題 | EfficientNet 的 Confidence 以 %predicted 數值直接作為 mL 使用，且 %predicted 越低（病情越重）範圍反而越窄，與臨床直覺相反 |

### 4. 以對照實驗證實資訊洩漏

| 模型（Quantile Regression） | 驗證分數 | Private | Public |
|---|---|---|---|
| 不使用 %predicted（第一名做法） | −7.0169 | −6.8590 | −6.9280 |
| 使用各週 %predicted（有洩漏） | **−6.9844** | **−7.0409** | **−6.8849** |

有洩漏的模型在驗證與 public 上表現最佳，private 卻表現最差。五個模型在 public 與 private 排行榜上的排名幾乎相反，顯示小樣本 public 分數（約 15% 測試病人）無法作為模型選擇依據。

### 5. 嚴謹驗證：分組交叉驗證 × 多隨機種子

以病人為單位分組的 5 折交叉驗證，重複 3 個隨機種子，並以配對方式與基準比較；驗證病人僅能取得第一次回診的資訊，以模擬真實預測情境。

| 模式 | 平均分數 ± 標準差 | 與基準的配對差異 | 優於基準的種子數 |
|---|---|---|---|
| 不使用 %predicted（基準） | −7.0253 ± 0.0111 | — | — |
| 各週 %predicted，**有洩漏的驗證** | −6.8247 ± 0.0087 | +0.2006 | 3/3 |
| 各週 %predicted，**模擬真實的驗證** | −7.1582 ± 0.0169 | −0.1329 | 0/3 |
| 第一次回診 %predicted | −7.0420 ± 0.0098 | −0.0167 | 0/3 |
| 預測 FVC | −7.0410 ± 0.0074 | −0.0158 | 0/3 |

- 同一個模型，只要驗證設計模擬真實情境，就能偵測出洩漏，且方向與隱藏測試集結果一致。
- 本專題提出的兩個臨床特徵，在單次測試中 private 分數分別提升 0.019 與 0.009，但交叉驗證顯示並無穩定改善。可能原因是這些特徵與下降速度的相關性很弱，在僅 176 位病人的情況下反而引入雜訊。

### 6. 完整重現與拆解實驗

| 模型 | Private | Public |
|---|---|---|
| 第一名原作者 | −6.8305 | — |
| **本專題完整重現（EfficientNet 45% + QR 55%）** | **−6.8308** | −6.8952 |
| 僅 CT（EfficientNet） | −6.8679 | −6.9297 |
| 僅表格（QR） | −6.8405 | −6.9139 |
| 線性基線（參考） | −6.8614 | −6.8904 |

- 重現結果與原作者相差 0.0003，差異來自 GPU 運算的非確定性與 QR 模型的重新訓練。
- 單獨使用 CT 的模型未優於線性基線；與 QR 混合後提升約 0.01。然而同一 QR 模型在不同次訓練間即相差 0.0185，因此在此資料量下，CT 影像的額外貢獻無法確定。
- EfficientNet 的權重由原作者以全部訓練病人訓練，無法進行交叉驗證，為此比較的限制。

---

## 限制

- 訓練資料僅 176 位病人，所有結論的不確定性都較大。
- Private 與 public 分數各僅來自一次提交，且測試病人數有限。
- 未重新訓練 EfficientNet，因此性別編碼錯誤修正後的效果未評估。
- 變異數不同質的觀察僅來自散佈圖，未進行統計檢定。

## 與研究計畫的關聯

本專題的學習可直接應用於「術前 BODE 指數對肺移植後拔管失敗之預測價值」：

- **避免資訊洩漏**：預測時間點為術前，應嚴格只使用術前資料，術中與術後資訊不可進入模型。
- **小樣本下優先考慮可解釋模型**：肺移植病人數少，簡單模型可能已足夠，且較易被臨床採用。
- **驗證需以病人分組並模擬真實情境**，並以交叉驗證與重複實驗確認結果的穩定性。
- **以臨床知識設計特徵**：如分別分析 BODE 的四個組成（BMI、FEV1、呼吸困難程度、6 分鐘步行距離）。

---

## 檔案說明

| 檔案 | 內容 |
|---|---|
| `01_EDA_and_baseline.ipynb` | 探索性資料分析、評分公式、線性基線模型 |
| `02_quantile_regression_percent_experiments.ipynb` | 第一名 QR 模型（相容現行環境的改寫版），四種 %predicted 用法的實驗 |
| `03_first_place_reproduction_and_ablation.ipynb` | 第一名完整解法（需 Kaggle 原始環境），加上拆解實驗開關 |
| `04_grouped_cv.ipynb` | 分組 5 折交叉驗證 × 3 個隨機種子 |

所有 notebook 皆於 Kaggle Notebooks 執行。`03` 需在 Kaggle 選擇「Pin to original environment」並掛載原作者的模型權重資料集。

## 致謝與參考

- 第一名解法：Artyom Kulakov（[GitHub](https://github.com/artkulak/osic-pulmonary-fibrosis-progression)）。`03` 的程式碼來自其公開 notebook，僅新增拆解實驗的開關；`02`、`04` 的模型架構亦改寫自該解法。
- 第一名、第二名、第三名的 private score 引用自 Fibrosis-Net 論文（Frontiers in Artificial Intelligence, 2021）。
- 本專題在 AI 工具（Claude）的輔助下學習程式並撰寫部分程式碼；分析方向、臨床解讀與結論由作者判斷。
