InnoDB 在 buffer pool 內，依實際查詢自動建立記憶體內 hash 索引。它建在既有 B+ Tree 索引頁上。
- InnoDB 根據搜尋模式自行決定 AHI，只能整體開關
- AHI 不屬於 redo / undo 保護範圍，重啟後會重新累積

##### Structure
- Key：`fold(index_id, 索引欄位前綴)`
- Value：指向 buffer pool page 內 record 的指標
![How the adaptive hash index works with the InnoDB buffer pool](https://planetscale.com/assets-2024/blog/content/the-mysql-adaptive-hash-index/ahi-pool-diagram.jpg)