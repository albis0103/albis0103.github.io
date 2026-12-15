兩個層級
- page 內的 record 分群 (Page Directory)
- page 間的邏輯分群 (extent / segment / tablespace)

#### Page Directory
- Page 預設 16KB (`innodb_page_size` 可設 4/8/16/32/64)
- record 以單向 linked list 依 key 排序，`Infirmum`$\rightarrow$ `other pages` $\rightarrow$ `Supremum` 
[![254](https://upic-oss.oss-cn-beijing.aliyuncs.com/blog/index_page.png)](https://upic-oss.oss-cn-beijing.aliyuncs.com/blog/index_page.png)
- 
InnoDB 將 record 分組：
![[Pasted image 20261110001737.png]]
- 每個群組最後一筆 record 為群組 owner (ex. `#8`)，header 會記錄群組 record 數 `n_owned`
- **Page Directory** 是 slots array，每個 slot 指向群組 owner
- 插入時，群組 record數 ≥8 會分裂成兩個群組，新增一個 slot
##### Search 流程
- 對 slot array 做 binary search 定為群組
- 在群組內線性走訪

#### Page 間：Extent / Segment 分群

![[Pasted image 20261110004908.png]]
##### Extent
連續 page 分配單位，解決分配問題
- ex. page: 16KB, extent = 連續 page  = 1MB
extent state: （`XDES` 紀錄）
- `FREE` ：全空，`tablespace`的 free list
- `FREE_FRAG`：部分使用的 fragment extent
- `FULL_FRAG`：已滿的 fragment extent
##### Segment
紀錄自己已有哪些 extent 和 page，分配、回收已 Segment 為單位
- Leaf Node Segment
- Non-leaf Node Segment（可能很多 extent）
由 `INODE Entry` 描述，包含
- `Segment id`
- 三條 extent linked list：`FREE` , `NOT_FULL`,` FULL`
- 32 碎片 page 的位置 array: `FRAG_ARR`

##### Tablespace 
每張表有自己的 tablespace `.idb` 對應 disk 上一個或多個檔案
- Page 0： `FSP_HDR` (tablespace header)，包含前256個 extent 的 `XDES` entries
- Page 1：`IBUF_BITMAP` 紀錄 change buffer 相關資訊
- Page 2：`INODE`（存 segment `INODE` entry）
- 之後每 256 個 extent 用 `XDES` page 紀錄範圍內 extent 狀態

##### 分配策略
Segment 剛建立資料兩很少
1. 前 32 pages ：從碎片區（fragment extent）零散分配 page
2. 超過 32 page，直接以完整 extent 為單位申請
##### 解決 Fragmentation
- **External**：Segment 擴張一次拿走連續的 64 個 pages, 之後 segment 分裂出新 page 可以直接從 extent 拿
- **Internal**：segment 前 32 page 從 fragment extent 分配

#### 回收 reclamation
##### Record 層：Delete 標記
`DELETE` 先用 record header 的 `delete-mark` 標記，record 還在page裡，等沒有任何 read view 需要時，背景 `purge thread` 才真正移除，把空間放到 free list

##### Page 層：內碎嚴重會合併、釋放
page utilization 低於 `MERGE_THRESHOLD`時，InnoDB 會嘗試與相鄰 page 合併。清空後歸還空閑 page 給 segment

##### Extent 層：歸還給 tablespace
Extent 內 64 pages 全部釋放後，該 extent 離開 segment，被放到 tablespace 的 `FREE list`

##### 檔案層：大小不變
extent 會到 tablespace 的 `FREE list`，tablespace 大小不會縮小，只會有可重用的 hole
