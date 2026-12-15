1. `table_open_cache`
2. `innodb_buffer_pool_size`
3. `innodb_buffer_pool_instances`
4. `innodb_perge_threads`
5. `innodb_read_io_threads`
6. `innodb_write_io_threads`
7. `innodb_read_ahead_threshold`
8. `innodb_sync_array_size`
9. `innodb_sync_spin_loops`
10. `innodb_adaptive_hash_index`
11. `tmp_table_size`
12. `innodb_random_read_ahead`
13. `table_open_cache_instances`
14. `thread_cache_size`
15. `innodb_io_capacity`
16. `innodb_lru_scan_depth`
17. `innodb_spin_wait_delay`
18. `innodb_adaptive_hash_index_parts`
19. `innodb_page_cleaners`
20. `innodb_flush_neighbors`

#### Buffer Pool
- `innodb_buffer_pool_size`
	- InnoDB cache 資料頁跟索引頁的 Memory Size (8.0 可線上調整)，以 chunk 為單位
- `innodb_buffer_pool_instances`
	- 將 buffer pool 切成多個實例，每個實例有獨立的 free list, flush list, LRU list, mutex，將低 concurrency mutex 競爭
- `innodb_lru_scan_depth`
	- 用於尋找可釋放的 free page, 每次 `page cleaner` 定期掃描 LRU list 尾端 page 數，值越大 flush 越積極
	- 掃描量 $=$`lru_scan_depth` $\times$ `instances`
#### 預讀 Read-ahead
- `innodb_read_ahead_threshold`
	- 當 extent (64 pages) 內順序存取頁數超過此閥值，InnoDB 非同步預取下個 extent
- `innodb_random_read_ahead`
	- 一個 extent 內有多個頁在 buffer pool 時，是否預取該 extent 其餘頁。可能污染 buffer pool

#### Flush 與 I/O
- `innodb_io_capacity`
	- 告知 innoDB 儲存裝置可承受的 I/O 速率 (IOPS)，決定 flush dirty page 與 change buffer merge 的速度
- `innodb_page_cleaners`
	- page cleaner 的 thread 數量，上限不超過 buffer pool instance 數
- `innodb_flush_neighbors`
	- 寫入 dirty page時，是否一併寫同 extent 內相鄰的 dirty page。0 不刷，1 刷相鄰 page，2 刷整個 extent

#### Thread
- `innodb_read_io_threads`
	- 處理 read-ahead 與其他 read 請求的非同步 I/O threads 數量
- `innodb_write_io_threads`
	- 處理 dirty page 寫回的非同步 I/O threads 數量
這兩者在 async I/O 啟用時決定背景 I/O 並行，在高 I/O 並行下才有調整價值
- `innodb_purge_threads`
	- 執行 purge 的背景 threads 數，清除沒有任何 read view 需要的 undo log record、被標記刪除的 index record

#### Concurrency Control
- `innodb_adaptive_hash_index`
	- 是否啟用 AHI