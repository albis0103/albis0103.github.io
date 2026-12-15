# `lsof` 指令

`lsof`（list open files）列出**行程目前開啟的檔案**。在 Unix 中，一般檔案、目錄、block/character device、socket（TCP/UDP/Unix domain）、pipe、FIFO、memory-mapped 檔案等都以 file descriptor 表示，所以 `lsof` 也能用來查網路連線與連接埠佔用。資料來源主要是 `/proc/<pid>/fd`、`/proc/<pid>/maps`、`/proc/net/*`（Linux），一般使用者只能看到自己行程的完整資訊，查看其他使用者的行程需要 root。

## 輸出欄位

|欄位|意義|
|---|---|
|COMMAND|行程名稱（預設只顯示前 9 字元）|
|PID|行程 ID|
|USER|行程擁有者|
|FD|file descriptor 或特殊類型|
|TYPE|節點類型：REG、DIR、CHR、BLK、FIFO、IPv4、IPv6、unix、sock 等|
|DEVICE|裝置編號（major,minor）或 socket 位址|
|SIZE/OFF|檔案大小或目前偏移量|
|NODE|inode 編號，或網路協定（TCP/UDP）|
|NAME|檔案路徑，或連線資訊 `local->remote (STATE)`|

**FD 欄位**：數字加模式字元，表示存取模式：`r` 唯讀、`w` 唯寫、`u` 讀寫（如 `3u`）。特殊值包含：

- `cwd`：目前工作目錄
- `rtd`：root 目錄
- `txt`：執行檔本體
- `mem`：memory-mapped 檔案（含共享函式庫）
- `DEL`：mapped 檔案已被刪除

## 常用選項

|選項|作用|
|---|---|
|`-i [spec]`|篩選網路檔案，如 `-i :80`、`-i TCP`、`-i @10.0.0.1:443`、`-iTCP:1-1024`|
|`-p PID`|指定 PID（可用逗號分隔，`^PID` 排除）|
|`-u USER`|指定使用者（`^USER` 排除）|
|`-c NAME`|指定行程名稱前綴|
|`+D DIR`|遞迴列出目錄下所有被開啟的檔案（較慢）|
|`+d DIR`|只列出目錄第一層|
|`-t`|只輸出 PID（terse），便於搭配 `kill`|
|`-n`|不做 DNS 反向解析|
|`-P`|不把連接埠號轉成服務名稱|
|`+L1`|列出 link count 小於 1 的檔案，即已刪除但仍被開啟|
|`-a`|讓多個篩選條件以 AND 組合（預設是 OR）|
|`-r N`|每 N 秒重複輸出|
|`-U`|只列出 Unix domain socket|

**重點**：多個篩選選項預設為 **OR**，不是 AND。例如 `lsof -u root -i` 會同時列出 root 的所有檔案與所有網路檔案；要取交集需加 `-a`：`lsof -a -u root -i`。

## 實用範例

```bash
# 誰佔用了 8080 連接埠
sudo lsof -nP -i :8080

# 列出所有處於 LISTEN 狀態的 TCP 連接埠
sudo lsof -nP -iTCP -sTCP:LISTEN

# 某個行程開啟的所有檔案
lsof -p 1234

# 某個使用者的所有網路連線（AND 組合）
sudo lsof -a -u www-data -i

# 哪些行程正在使用某個檔案或掛載點（卸載失敗時）
lsof /mnt/data
lsof +D /mnt/data

# 找出已刪除但仍佔用空間的檔案
sudo lsof +L1
sudo lsof -nP | grep '(deleted)'

# 只取 PID，終止佔用某連接埠的行程
sudo kill $(sudo lsof -t -i :8080)

# 統計各行程開啟的 FD 數量（排查 "Too many open files"）
sudo lsof -n | awk '{print $2}' | sort | uniq -c | sort -nr | head
```

## 常見用途

- **連接埠衝突**：`Address already in use` 時，用 `-i :PORT` 找出佔用者。
- **`umount` 失敗（target is busy）**：用 `lsof +D <mountpoint>` 或 `lsof <mountpoint>` 找出仍在使用的行程。
- **磁碟空間未釋放**：`df` 顯示已滿、`du` 加總卻較小時，用 `lsof +L1` 找出被刪除但仍開啟的檔案。釋放方式是結束該行程，或透過 `: > /proc/<pid>/fd/<fd>` 將檔案截斷為 0。
- **FD 洩漏**：觀察特定 PID 的 FD 數量變化，搭配 `ulimit -n` 與 `/proc/<pid>/limits` 判斷是否逼近上限。
- **連線排查**：查看某行程的對外連線與狀態（ESTABLISHED、CLOSE_WAIT、TIME_WAIT）。大量 CLOSE_WAIT 通常表示應用程式未關閉 socket。

## 注意事項

- 不加 `sudo` 時，只能看到自己的行程；其他行程會被靜默略過，容易誤判「沒有佔用」。
- `+D` 會遞迴走訪整個目錄樹，在大目錄上很慢；只需第一層時用 `+d`。
- 在大量行程的系統上，不篩選直接執行 `lsof` 開銷較大。
- 容器內只能看到該 PID namespace 的行程。
- 純查連接埠時，`ss -tlnp`（iproute2）通常更快，因為它直接透過 netlink 讀取 socket 資訊，不必逐行程掃描 `/proc`。`lsof` 的優勢在於統一涵蓋檔案與網路。

## 與 `df`、`du` 的關係

`df` 讀取檔案系統統計，`du` 加總可見檔案大小，`lsof` 則補上「已刪除但仍被行程持有」這個兩者看不到的部分，三者搭配可完整定位磁碟空間問題。