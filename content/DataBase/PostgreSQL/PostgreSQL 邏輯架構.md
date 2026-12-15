![[Pasted image 20261203155230.png]]
![[Pasted image 20261203203856.png]]
### 邏輯結構

|層級|定義|對應磁碟位置|
|---|---|---|
|Cluster|由一個 postmaster 管理、共用同一個 `PGDATA` 的所有 database|`PGDATA` 目錄|
|Database|cluster 內彼此隔離的資料庫，連線時只能存取一個|`base/<database_oid>/`|
|Schema|database 內的命名空間（如 `public`），純邏輯概念|無獨立目錄|
|Relation|table、index、sequence、materialized view 等|`base/<db_oid>/<relfilenode>`，超過 1GB 切成 `.1`、`.2`|
|Page|relation 檔案的存取單位，預設 8KB|檔案內的固定偏移|
|Tuple|一筆資料的一個版本|page 內|

Tablespace 不在階層內，它決定 relation 檔案存放的目錄。預設有 `pg_default`（`base/`）與 `pg_global`（`global/`，存放 `pg_database` 等 cluster 層級的表）。自建的 tablespace 會在 `pg_tblspc/` 下建立符號連結。

每個 relation 的檔案有多個 fork：主檔存資料，`_fsm` 是 free space map，`_vm` 是 visibility map（僅 table 有），`_init` 僅 unlogged table 使用。

### 架構元件（第一張圖）

#### Processes

- **postmaster**：最先啟動，初始化 shared memory，並監督所有子 process。client 連線時，它 fork 出一個 backend。
- **Backend**：一個連線對應一個 process，執行 SQL，並直接操作 shared memory。
- **walwriter**：定期把 WAL buffers flush 到 `pg_wal`。
- **checkpointer**：依 `checkpoint_timeout`（預設 5 分鐘）或 WAL 用量觸發 checkpoint，把 dirty page 全部寫回 data files，並回收舊的 WAL。
- **bgwriter**：持續少量寫回 dirty page，維持足夠的空 buffer，減少 backend 自己寫盤的機會。
- **autovacuum launcher / worker**：清理 dead tuple，並更新 `_vm` 與 `_fsm`。

另有 logger、WAL archiver（啟用歸檔時）等 process，圖中未畫出。

#### Shared memory

- **shared_buffers**（預設 128MB）：以 8KB page 為單位快取 table 與 index 的資料，被修改的 page 標為 dirty。置換採用 clock-sweep，不是 LRU。
- **WAL buffers**：暫存尚未寫盤的 WAL record。
- **SLRU buffers**：快取 `pg_xact`（commit 狀態）、`pg_subtrans`、`pg_multixact`、`pg_commit_ts`、`pg_notify`、`pg_serial` 等狀態檔，各有對應的 `*_buffers` 參數。
- 圖中未畫出的共享結構還有 lock table 與 proc array。

#### On disk

- **Data files**：資料頁與其 fork。
- **WAL segments**：預設每個 16MB。
- **State files**：`pg_xact` 記錄每個 transaction 是 committed 還是 aborted，`pg_multixact` 用於 shared row lock，`pg_subtrans` 記錄 subtransaction。

#### 每個 process 私有的記憶體

- `work_mem`（預設 4MB）：單一 sort 或 hash 操作的上限，超過就寫到暫存檔。
- `maintenance_work_mem`（預設 64MB）：VACUUM、CREATE INDEX 等維護操作使用。
- `temp_buffers`（預設 8MB）：暫存表專用。

### 寫入一筆 UPDATE 的流程

1. backend 在 `shared_buffers` 中找到目標 page，沒有就從 data files 讀入。
2. backend 在該 page 寫入新版本的 tuple，舊版本保留在 page 內，page 標為 dirty。
3. backend 同時把 WAL record 寫入 WAL buffers，WAL 必須先於 data page 落盤。
4. COMMIT 時，WAL buffers flush 並 fsync 到 `pg_wal`，並在 `pg_xact` 標記該 transaction 為 committed。
5. dirty page 之後由 bgwriter 或 checkpointer 非同步寫回 data files。
6. 舊版本 tuple 在沒有任何 transaction 還能看見之後，由 autovacuum 回收。

### 核對狀態

- 已對照官方文件核對：`PGDATA` 目錄內容、fork 種類、`shared_buffers` / `work_mem` / `maintenance_work_mem` / `temp_buffers` 預設值、各 SLRU buffer 參數。
- 以下是我記憶中的數字，尚未查證：WAL segment 16MB、`checkpoint_timeout` 5 分鐘、clock-sweep 置換、各 process 的分工描述。寫進報告前建議對照官方文件第 30 章與第 66 章。
- 統計資訊子系統在新版本的實作方式我沒有查證，所以圖中沒有畫 stats collector。