Unix-like 檔案系統中描述單一檔案物件的資料結構，紀錄物件的 metadata 跟 Data block 位置
- File, Directory, Symbolic link, Device file 等每個 File 對應一個 inode，File system 用唯一 Inode number 識別

##### 欄位

| 欄位                                                  | Example `a.txt`                                                                                 |
| --------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| `Access`<br>：檔案類型與權限<br>（`rwx, setuid,..`）          | `Access:(0755/-rwxr-xr-x)`                                                                      |
| `uid/gid`<br>：Owner 去群組                             | `Uid: 1000 , Gid: 1000`                                                                         |
| `size`<br>：邏輯檔案大小（bytes）                            | `Size 1024`                                                                                     |
| `blocks`<br>：實際檔案大小幾個 blocks<br>（blocks, 512 bytes） | `block: 3`                                                                                      |
| `timestamp`<br>：建立、修改、存取時間                          | `Access: 2026-12-13 11:11:00`<br>`Modify: 2026-12-13 11:50:99`<br>`change: 2026-12-13 12:00:98` |
| `link count`<br>：指向該 `inode` 的 hard link 數          | `Links: 1`                                                                                      |
| `block mapping`<br>：指向實際 Data block                 |                                                                                                 |

### Block mapping

**ext2 / ext3：間接指標。** 以 4 KiB block、4-byte 指標為例，一個 block 可放 1024 個指標：

|指標|可定址容量|
|---|---|
|12 個 direct|48 KiB|
|1 個 single indirect|4 MiB|
|1 個 double indirect|4 GiB|
|1 個 triple indirect|4 TiB|

這是指標結構的定址能力，實際檔案上限另受檔案系統其他欄位限制。

**ext4：extent tree。** 一個 extent 以「起始邏輯區塊、長度、起始實體區塊」描述一段連續空間。大型連續檔案所需的 metadata 遠少於逐塊記錄指標。
##### Example: `filefrag -v a.txt`
```
File size of a.txt is 12288 (3 blocks of 4096 bytes)
 ext:     logical_offset:        physical_offset: length:   expected: flags:
   0:        0..       2:   13403256..  13403258:      3:             last,eof
t: 1 extent found
```

#### open `a.txt `complete process
1. 讀取根目錄的 inode（ext4 固定為 2）
2. 從根目錄的資料區塊查出 `home` 的 inode number
3. 讀取 `home` 的 inode 與資料區塊，查出 `a.txt` 的 inode number
4. 讀取 `a.txt` 的 inode，檢查權限，再依 block mapping 讀取資料


### Hard link 與 Symbolic lnk

|               | Hard link                            | Symbolic link                        |
| ------------- | ------------------------------------ | ------------------------------------ |
| inode         | 與原檔案相同                               | 有自己 inode                            |
| 內容            | 另個 directory entry                   | 目標路徑字串                               |
| 跨 File System | 不可                                   | 可                                    |
| 黨名刪除後         | 可存取                                  | 不可                                   |
| 圖示            | ![[Pasted image 20261213113156.png]] | ![[Pasted image 20261213113204.png]] |
#### Linux 刪除檔案條件 = Unlink + Reference Count = 0（連結數）
1. process A open `file 1`：count + 1
2. User rm `file 1`： Directory 指向 inode 的 link 斷了，但 Process 指著
**Kernel 不會回收 Inode 與 data block**


### 常用指令

bash

```bash
ls -i file              # 顯示 inode number
stat file               # 顯示 inode metadata
df -i                   # 各檔案系統的 inode 使用量
find /path -inum 12345  # 依 inode number 找檔名
find /path -samefile f  # 找出 f 的所有 hard link
```