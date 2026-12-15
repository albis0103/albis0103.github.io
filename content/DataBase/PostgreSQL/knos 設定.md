# PostgreSQL 常用組態設定

預設值以 PG 16/17 為準。改動方式：編輯 `postgresql.conf`，或用 `ALTER SYSTEM SET ...`（寫入 `postgresql.auto.conf`）。`context = postmaster` 的參數需重啟，其餘用 `SELECT pg_reload_conf();` 即可。可用 `SELECT name, setting, context, pending_restart FROM pg_settings WHERE name = '...';` 確認。

## 1. 連線

|參數|預設|說明|
|---|---|---|
|`listen_addresses`|`localhost`|對外服務需改為 `'*'` 或指定 IP，並同步設定 `pg_hba.conf`|
|`max_connections`|100|每條連線是一個 backend process。連線數高時用 PgBouncer，不要硬調高|
|`superuser_reserved_connections`|3|保留給 superuser 的連線槽|
|`password_encryption`|`scram-sha-256`|與 `pg_hba.conf` 的 `scram-sha-256` method 對應|

## 2. 記憶體
- `share memory`: 即 buffer pool，是 PostgreSQL 共享的 page cache
- `work mem`：單一運算(sort, join, hash aggregate)可使用的記憶體上線，即對應 buffer size(ex. MySQL:`sort_buffer_size`, `join_buffer_size`..)

|參數|預設|建議起點|
|---|---|---|
|`shared_buffers`|128MB|約 25% RAM|
|`work_mem`|4MB|依查詢型態 4–64MB。單位是每個 sort/hash 節點，不是每連線|
|`maintenance_work_mem`|64MB|512MB–2GB（VACUUM、CREATE INDEX）|
|`autovacuum_work_mem`|-1（沿用上者）|可獨立限制 autovacuum worker|
|`effective_cache_size`|4GB|約 50–75% RAM。只是 planner 的估計值，不會配置記憶體|
|`hash_mem_multiplier`|2.0|hash 操作可用 `work_mem × 此值`|
|`huge_pages`|`try`|shared_buffers 較大時建議啟用並在 OS 預留|

`work_mem` 的最壞情況記憶體用量約為 `max_connections × 每查詢節點數 × work_mem`，設定時要估算這個上限。

## 3. WAL 與 Checkpoint

|參數|預設|建議|
|---|---|---|
|`wal_level`|`replica`|邏輯複寫需 `logical`|
|`max_wal_size`|1GB|寫入量大時調到 4–16GB，減少 checkpoint 頻率|
|`min_wal_size`|80MB|可調高避免 WAL 檔頻繁回收|
|`checkpoint_timeout`|5min|10–15min|
|`checkpoint_completion_target`|0.9|維持 0.9|
|`wal_compression`|`off`|可用 `lz4` 或 `zstd`，以 CPU 換 WAL 體積|
|`synchronous_commit`|`on`|可容忍少量資料遺失時設 `off`（不會損毀資料，只可能遺失最近的 commit）|
|`fsync`、`full_page_writes`|`on`|不要關閉|

用 `log_checkpoints = on` 觀察 checkpoint 是由 `time` 還是 `wal` 觸發。多數為 `wal` 觸發代表 `max_wal_size` 太小。

## 4. Planner 與 I/O

|參數|預設|建議|
|---|---|---|
|`random_page_cost`|4.0|SSD/NVMe 設 1.1–1.5|
|`effective_io_concurrency`|1|SSD 設 100–200|
|`default_statistics_target`|100|分佈偏斜的欄位可個別 `ALTER TABLE ... SET STATISTICS`|
|`jit`|`on`|OLTP 若遇到 JIT 編譯負擔可關閉|

PG 18 新增 `io_method`（`worker`、`io_uring`、`sync`），可啟用非同步 I/O。

## 5. 平行查詢

|參數|預設|
|---|---|
|`max_worker_processes`|8|
|`max_parallel_workers`|8|
|`max_parallel_workers_per_gather`|2|
|`max_parallel_maintenance_workers`|2|

`max_worker_processes ≥ max_parallel_workers ≥ max_parallel_workers_per_gather`，且不應超過 CPU 核心數太多。

## 6. Autovacuum

|參數|預設|說明|
|---|---|---|
|`autovacuum`|`on`|不要關閉|
|`autovacuum_max_workers`|3|表多、更新量大時調高|
|`autovacuum_naptime`|1min||
|`autovacuum_vacuum_scale_factor`|0.2|大表應調小，例如 0.01–0.05，否則觸發過晚|
|`autovacuum_analyze_scale_factor`|0.1||
|`autovacuum_vacuum_cost_limit`|-1（沿用 `vacuum_cost_limit` 200）|I/O 允許時調高到 1000–2000|
|`autovacuum_vacuum_cost_delay`|2ms||

熱點大表建議用 per-table 設定：

```sql
ALTER TABLE big_tbl SET (autovacuum_vacuum_scale_factor = 0.01,
                         autovacuum_vacuum_threshold = 5000);
```

## 7. 記錄與監控

```conf
logging_collector = on
log_min_duration_statement = 500ms   # 慢查詢，預設 -1（關閉）
log_checkpoints = on
log_lock_waits = on                  # 超過 deadlock_timeout 的鎖等待
log_autovacuum_min_duration = 0      # 記錄 autovacuum 活動
log_temp_files = 0                   # work_mem 不足而落盤的排序/hash
log_line_prefix = '%m [%p] %q%u@%d '
shared_preload_libraries = 'pg_stat_statements'   # 需重啟
track_io_timing = on
```

## 8. 逾時保護

|參數|預設|說明|
|---|---|---|
|`statement_timeout`|0|建議依角色或資料庫設定，不要全域一刀切|
|`lock_timeout`|0|DDL 前設定可避免排隊鎖住整個表|
|`idle_in_transaction_session_timeout`|0|建議 30s–5min，避免閒置交易阻擋 vacuum|
|`deadlock_timeout`|1s||
|`tcp_keepalives_idle`|0（OS 預設）|防止連線被中間設備斷線|

## 9. 複寫

|參數|預設|
|---|---|
|`max_wal_senders`|10|
|`max_replication_slots`|10|
|`hot_standby`|`on`|
|`max_slot_wal_keep_size`|-1（無限制）|
|`synchronous_standby_names`|空|

replication slot 落後時會無限保留 WAL 而撐爆磁碟，建議設定 `max_slot_wal_keep_size`。

## 範例：16GB RAM、SSD、OLTP 為主

```conf
shared_buffers = 4GB
effective_cache_size = 12GB
work_mem = 16MB
maintenance_work_mem = 1GB
max_wal_size = 8GB
checkpoint_timeout = 15min
checkpoint_completion_target = 0.9
random_page_cost = 1.1
```


|參數|預設|調整理由|
|---|---|---|
|`shared_buffers`|128MB|預設為極小機器設計，設約 25% RAM|
|`effective_cache_size`|4GB|只影響 planner 的 index 與 seq scan 取捨，設約 50–75% RAM|
|`work_mem`|4MB|預設偏小，排序和 hash 容易落盤，視查詢調到 16–64MB|
|`maintenance_work_mem`|64MB|VACUUM 和 CREATE INDEX 的速度直接受影響，設 512MB–1GB|
|`max_wal_size`|1GB|預設會造成 checkpoint 過於頻繁，設 4–16GB|
|`random_page_cost`|4.0|預設是為 HDD 設計，SSD 設 1.1|
|`listen_addresses`|`localhost`|需要遠端連線時才改，並配合 `pg_hba.conf`|

## 視情況調整

- `max_connections`：預設 100 通常夠用。連線數不足時優先加連線池（PgBouncer），不要直接調大。
- `effective_io_concurrency`：SSD 可調到 200，影響 bitmap heap scan 的預讀。
- `checkpoint_timeout`：寫入量大時調到 15min。
- `autovacuum_vacuum_scale_factor`：只針對大表用 per-table 設定調小，不用改全域。
- `idle_in_transaction_session_timeout` 和 `statement_timeout`：建議設定，預設為 0（不限制），但用 role 或 database 層級設定比全域好。
- `shared_preload_libraries = 'pg_stat_statements'`：需要查慢查詢時才加，需重啟。
- `log_min_duration_statement`：預設關閉，排查效能問題時設 500ms–1s。

## 不用動

`fsync`、`full_page_writes`（關掉有資料損毀風險）、`checkpoint_completion_target`（預設 0.9 已合理）、`autovacuum_naptime`、`deadlock_timeout`、平行查詢相關參數、`wal_level`（除非要做邏輯複寫）。

最小可用的調整組合：

```conf
shared_buffers = 25% RAM
effective_cache_size = 50~75% RAM
work_mem = 16MB
maintenance_work_mem = 1GB
max_wal_size = 8GB
random_page_cost = 1.1
```

其餘等有具體效能問題（慢查詢、checkpoint 頻繁、bloat）再依觀測結果個別調整。