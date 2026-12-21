#### D&M IS Success Model
衡量資訊系統成效的模型，**品質**會**影響使用**跟**滿意度**，影響系統效用
![[Pasted image 20261221095106.png]]


#### 任務科技適配 TTF Task Technology Fit
工具越貼近實際需求、使用者用得上，績效跟系統成功率才會提升

#### 科技接受模型 TAM Technology Acceptance Model
外部決定使用者對 IS 的有用性與易用性認知，決定 IS 實際成敗
![[Pasted image 20261221103633.png]]
#### 資訊系統定義
為了回應外在環境，基於 IS 在組織與管理上的解決方案
![[Pasted image 20261221104325.png]]
#### IS 互補性資產 Complementary Assets
組織要讓 IT 投資發會績效，除了系統本身，還需搭配互補資源與能力（組織、管理、社會）

#### TOE 架構（Technology  - Organization  - Environment Framework）
透過三大構面（組織、科技、環境）分析組織採納新科技的框架

#### Data Lifecycle
資料從產生到最終銷毀，經歷的每個階段跟管理活動的集合。

![[Pasted image 20261221104718.png]]

| 階段                 | 內容                            | 控制                                                  |
| ------------------ | ----------------------------- | --------------------------------------------------- |
| 1. 建立<br>（Create）  | 資料產生、截取<br>包含使用者輸入、感測器、log... | 資料分類與標記（Classification / Labeling）<br>來源追朔（lineage） |
| 2. 儲存<br>（Store）   | 寫入資料庫、檔案系統並作備份                | 靜態加密（at-rest encryption）<br>存取控制（RBMS）<br>金曜儲存（KMS） |
| 3. 使用<br>（Use）     | 查詢、分析、處理                      | 最小權限<br>去識別話<br>DLP (Data Loss Protection)          |
| 4. 共享<br>（Share）   | 內部傳遞或外部揭露<br>包花 API, 第三方提供..  | 保存政策<br>完整性驗證<br>DLP (Data Loss Protection)         |
| 5. 封存<br>（Archive） | 資料不再活躍但必須保留                   | 保存政策（retention policy）<br>完整性驗證（hash）               |
| 6. 銷毀<br>（Destroy） | 保存期滿後永久刪除                     | 加密抹除（crypto-shredding）<br>銷毀證明                      |


#### 信任校準 Trust Calibration
只使用者對自動化系統信任程度與該系統在特定任務真實能力對齊
- OverTrust 誤用：信任高於實際能力
- UnderTrust 棄用：信任低於實際能力
![[Pasted image 20261221104957.png]]

#### 自動化偏誤 Automation Bias
決策時過度賴自動化系統，在出現矛盾證據時仍選擇盲從的認知偏誤

#### 演算法厭惡 Algorithm Aversion
證據顯示演算法在特定任務決策更準確，但還是選擇人類判斷的心理偏見

#### 系統動力學 System Dynamics
分析系統隨時間變化的行為，主張系統行為由內部回饋結構決定，非外部
- Stock ：系統中累積量
- Flow：改變 Stock 的速率

- 正回饋(R)：放大變化
- 負回饋(B)：趨向目標


#### 說服認知模型 PKM
消費者察覺對方在說服自己，可能會防禦

#### 動機保護理論 PMT
是否採取保護行為取決威脅評估跟因應評估