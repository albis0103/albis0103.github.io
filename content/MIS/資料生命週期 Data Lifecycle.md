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
