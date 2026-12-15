# `df` 指令

`df`（disk free）回報**已掛載檔案系統**的空間使用狀況。資料來自 `statfs(2)` / `statvfs(2)` 系統呼叫，讀取的是檔案系統 superblock 層級的統計，不會逐檔掃描，所以速度很快。

## 基本語法

```
df [OPTION]... [FILE]...
```

不帶參數時，列出所有已掛載檔案系統，單位預設為 1K-block。指定 `FILE` 時，只顯示該檔案所在的檔案系統。

## 輸出欄位

|欄位|意義|
|---|---|
|Filesystem|裝置或來源（如 `/dev/nvme0n1p2`、`tmpfs`）|
|1K-blocks / Size|檔案系統總容量|
|Used|已使用量|
|Available|非特權使用者可用量|
|Use%|`Used / (Used + Available)`|
|Mounted on|掛載點|

**注意：** `Size ≠ Used + Available`。ext2/3/4 預設保留約 5% 區塊給 root（可用 `tune2fs -m` 調整），這部分不計入 Available，但計入 Size。Use% 的分母也是 `Used + Available`，因此可能比 `Used / Size` 略高。

## 常用選項

|選項|作用|
|---|---|
|`-h`|以 1024 為基底，自動換算 K/M/G（human-readable）|
|`-H`|以 1000 為基底（SI 單位）|
|`-T`|顯示檔案系統類型（ext4、xfs、tmpfs…）|
|`-i`|顯示 inode 使用量，而非區塊使用量|
|`-a`|包含 0 區塊的虛擬檔案系統（proc、sysfs 等）|
|`-t TYPE`|只顯示指定類型|
|`-x TYPE`|排除指定類型|
|`-l`|只顯示本機檔案系統（排除 NFS 等）|
|`--output=FIELD,...`|自訂欄位，如 `source,fstype,size,used,avail,pcent,target`|
|`--total`|末尾附加總計列|
|`-B SIZE`|指定區塊單位，如 `-BM`、`-BG`|

## 實用範例

```bash
# 最常用：易讀格式 + 檔案系統類型
df -hT

# 排除 tmpfs 與 devtmpfs，只看實際儲存裝置
df -hT -x tmpfs -x devtmpfs

# 查某個路徑所在的檔案系統
df -h /var/log

# 檢查 inode 耗盡（空間足夠卻無法建立檔案時）
df -i

# 自訂輸出並排序（依使用率）
df -h --output=source,size,used,avail,pcent,target | sort -k5 -hr
```

## 常見用途與排查

- **磁碟滿了**：先 `df -h` 找出哪個掛載點滿，再用 `du -xh --max-depth=1 /path | sort -h` 往下定位大目錄（`-x` 避免跨檔案系統）。
- **`No space left on device` 但 `df -h` 顯示還有空間**：用 `df -i` 檢查 inode 是否耗盡（大量小檔案常見）。
- **`df` 與 `du` 數值不一致**：常見原因是檔案已被刪除、但仍有行程持有 file descriptor，空間尚未釋放。可用 `lsof +L1` 或 `lsof | grep deleted` 找出，重啟該行程或 truncate 後釋放。其他原因包含保留區塊、掛載點被覆蓋（下層檔案被上層掛載遮蔽）、以及 btrfs/ZFS 的 snapshot 與 copy-on-write 機制。
- **容器環境**：容器內的 `df` 顯示的是 overlayfs，數值反映底層 host 檔案系統，不代表容器自身配額。

## 與 `du` 的差異

- `df`：檔案系統層級，讀 superblock 統計，快，反映實際已配置區塊。
- `du`：目錄/檔案層級，遞迴走訪並加總 `stat` 的 block 數，慢，只計算可見的檔案。

兩者觀察的層次不同，因此在上述情況下出現差異是正常的。