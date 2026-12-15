

## 一、起點與結果

- 症狀：Data 磁碟區 460 GiB，已用 410 GiB，可用 4.7 GiB，使用率 99%。
- 截圖設為「剪貼簿」不佔硬碟：不寫檔，只在記憶體，且新內容覆蓋舊內容。
- 已處理：
    - Xcode 本體已刪除（`xcode-select -p` 指向 Command Line Tools，`mdfind` 找不到 Xcode）。
    - `~/Library/Developer`（CoreSimulator 25 GB、Xcode 12 GB）已清除，剩 17 MB。
- 進行中：`/Library/Developer/CoreSimulator` 的模擬器映像（實際約 69 GB），映像仍被掛載，需停服務、卸載後才能刪。
- 決定刪除、尚未確認完成：Unity（`/Applications/Unity` 22 GB，見第七節）、lima（兩台 VM 都已確認可刪）。
- 待決定（見第五節清單）：Docker、重複檔案、快取等。

## 二、排查流程思路

原則：由外而內、由大到小逐層下鑽，每一層只看「最大的幾個」，找到嫌疑最大的資料夾再往下一層。

1. 確認問題：`df -h` 看磁碟實際用量與剩餘。
2. 看家目錄第一層：`du -h -d 1 ~ | sort -hr | head` 找出最大的資料夾。
3. 鑽進最大的資料夾（例如 `~/Library`），重複第 2 步。
4. 找單一大檔案：`find ... -size +500M`。
5. 家目錄加起來遠小於 `df` 的已用量時，去查家目錄以外：`sudo du -h -d 1 /System/Volumes/Data`，再查 `/Library`、`/Applications`。
6. 判斷能不能刪，依序問：
    - 能不能重建（快取、build 產物、套件快取）？
    - 對應的軟體還在不在（軟體已移除，其殘留可刪）？
    - 是不是自己的資料（錄影、資料庫、專案）？是的話由自己決定。
    - 是不是別的程式在管理（VM、Docker）？是的話用該程式的指令或介面刪，不要直接刪資料夾。
7. 刪完用 `df -h` 驗證。Finder 刪除的檔案要清空垃圾桶才釋放空間：`du -sh ~/.Trash`。

## 三、用到的指令

### 磁碟整體與下鑽

```bash
df -h /System/Volumes/Data                          # 整體用量（macOS 使用者資料所在磁碟區）
du -h -d 1 ~ 2>/dev/null | sort -hr | head -20      # 家目錄第一層排行
du -h -d 1 ~/Library 2>/dev/null | sort -hr | head -15
du -h -d 1 ~/Library/Application\ Support 2>/dev/null | sort -hr | head -15
du -sh /Applications/* 2>/dev/null | sort -hr | head -15
sudo du -h -d 1 /System/Volumes/Data 2>/dev/null | sort -hr | head -15   # 家目錄以外
sudo du -h -d 1 /Library 2>/dev/null | sort -hr | head -15
sudo du -h -x -d 2 /Library/Developer/CoreSimulator 2>/dev/null | sort -hr | head   # -x 不跨掛載點
```

### 找大檔案

```bash
find ~ -type f -size +500M 2>/dev/null -exec du -h {} + | sort -hr | head -30
```

### 剪貼簿與其他

```bash
osascript -e 'clipboard info'      # 剪貼簿各格式大小（位元組）
cmp A B && echo 相同                # 比較兩個檔案內容是否完全相同
du -sh ~/.Trash                    # 垃圾桶大小
lsof +L1                           # 已刪除但仍被程序開著的檔案（本次無大檔案）
```

### Docker / lima / 掛載

```bash
docker system df                   # image、container、volume、build cache 用量
docker builder prune               # 清 build cache
docker image rm <image...>         # 刪沒在用的 image
limactl list
limactl delete -f <vm名稱...>      # 刪 VM，不要直接 rm 資料夾
mount | grep -i coresimulator      # 查模擬器映像是否仍掛載
sudo launchctl list | grep -i simdisk
sudo launchctl bootout system/<服務名稱>
sudo hdiutil detach "<掛載點>" -force
```

## 四、指令語法速查

|指令 / 選項|意義|
|---|---|
|`A \| B`|pipe：A 的輸出交給 B|
|`2>/dev/null`|丟棄錯誤訊息|
|`du -h`|以 K/M/G 顯示|
|`du -d N`|只展開 N 層（macOS；GNU 版為 `--max-depth=N`）|
|`du -x`|不跨檔案系統（避免重複計算已掛載的映像）|
|`du -s`|只輸出總和|
|`df -h <路徑>`|該路徑所在磁碟區的容量與可用空間，查的是磁碟區，不是檔案|
|`sort -hr`|依帶單位的數字由大到小排序|
|`head -N`|只顯示前 N 行|
|`find -size +500M`|大於 500 MB|
|`find -exec CMD {} +`|對找到的檔案執行 CMD，`{}` 代表檔名；`+` 合併成一次執行|
|`awk '{print $5}'`|印出第 5 欄（檔名含空格會被切開）|
|`sed -E 's/.../\1/'`|以正規表示式取代，`\1` 為第一個括號群組|

查語法：`man <指令>`、`tldr <指令>`（需 `brew install tldr`）、explainshell.com。

## 五、發現與清理清單

### 安全、可重建

|項目|大小|做法|
|---|---|---|
|`~/.npm`|7 GB|`npm cache clean --force`|
|conda 套件快取|部分|`conda clean -a`|
|`~/Library/Caches`|16 GB|先 `du -h -d 1` 看明細再清|
|`~/.m2`、`~/.gradle`、`~/.cache`|各 0.5 至 1 GB|可清，下次建置重新下載|
|模擬器殘留 `~/Library/Developer`|37 GB|已刪|

### 重複或已用完

|項目|大小|說明|
|---|---|---|
|`Downloads/cc.en.300.vec`|4.2 GB|與專案內 `models/` 那份內容相同（`cmp` 已確認），刪 Downloads 那份|
|`archive.zip`|1.3 GB|已解壓出 `train.csv`|
|`idea-2026.1.1-aarch64.dmg`|1.4 GB|安裝檔|
|`My project`、`My project (1)`|各 2.2 GB|疑似重複的 Unity 專案，自行確認|

### 看用途決定

|項目|大小|說明|
|---|---|---|
|Docker.raw|20 GB|沒標 `U` 的 image 可刪；`docker builder prune`；volume 可能有資料庫資料，先確認|
|`.lima`|11 GB|使用者確認兩台 VM（default、my-linux）都可刪|
|`ScreenRecordings/*.mov`|8.5 GB|自己的錄影|
|Chrome `OptGuideOnDeviceModel`|4 GB|Chrome 本機 AI 模型，可從 Chrome 設定關閉|
|Neo4j Desktop|3.6 GB|內含資料庫，不用再從 App 內刪|
|Steam、Minecraft|2.4 GB、1 GB|看還玩不玩|
|`com.apple.wallpaper`|1.3 GB|動態桌布，在系統設定刪|
|Unity（含 Hub 編輯器）|22 GB|已決定全部刪除，流程見第七節。編輯器有 6000.0.30f1、6000.0.50f1、6000.1.5f1|

### 不要手動刪

- `~/Library/Application Support/Claude/vm_bundles`：Claude 桌面 App 的 VM，由 App 管理。
- `/Library/Developer/CommandLineTools`：約 4.5 GB，`xcode-select -p` 指向這裡，`git`、`clang` 等依賴它。

## 六、模擬器映像（CoreSimulator）處理流程

- 它是什麼：Xcode 附帶的 iOS、watchOS、tvOS 模擬器。與 Docker、Lima、VMware 無關。
- 為什麼佔空間：`/Library/Developer/CoreSimulator/Images` 約 69 GB，是各版本 runtime 的映像檔。
- 為什麼不能直接刪：`simdiskimaged`（root 常駐服務）會把映像掛載到 `/Library/Developer/CoreSimulator/Volumes/...`。重開機不會解決，因為服務會在開機後重新掛載。

步驟：

1. `sudo launchctl list | grep -i simdisk` 找出服務名稱。
2. `sudo launchctl bootout system/<名稱>`（失敗則 `sudo launchctl remove <名稱>`）。
3. `mount | grep -i coresimulator | sed -E 's/^.* on (.*) \(.*$/\1/' | while read -r mp; do sudo hdiutil detach "$mp" -force; done`
4. `mount | grep -i coresimulator` 必須沒有輸出。
5. `sudo rm -rf /Library/Developer/CoreSimulator`（只刪這個子資料夾，不要刪 `/Library/Developer`）。
6. `df -h /System/Volumes/Data` 驗證。

## 七、Unity 移除流程

前提：先關閉 Unity Editor 與 Unity Hub。

1. 確認要刪的東西（注意指令不要打錯字，查不到會被 `2>/dev/null` 吞掉）：
    
    ```bash
    du -sh /Applications/Unity "/Applications/Unity Hub.app" 2>/dev/null
    ls /Applications | grep -i unity
    ls ~/Library | grep -i unity
    ls ~/Library/Application\ Support | grep -i unity
    ```
    
    本機實際查到：`/Applications/Unity`（22 GB）、`~/Library/Unity`、`~/Library/Application Support/Unity`、`~/Library/Application Support/UnityHub`。
2. 刪除：
    
    ```bash
    rm -rf /Applications/Unity
    rm -rf ~/Library/Unity
    rm -rf ~/Library/Application\ Support/Unity ~/Library/Application\ Support/UnityHub
    rm -rf "/Applications/Unity Hub.app"     # 僅在 ls /Applications 有列出時才需要
    ```
    
    權限錯誤時加 `sudo`。
3. 其他殘留（可選，各約幾十 MB）：
    
    ```bash
    rm -rf ~/Library/Logs/Unity ~/Library/Caches/com.unity3d.* ~/Library/Caches/com.unity.*
    rm -rf ~/Library/Preferences/com.unity3d.*.plist ~/Library/Preferences/com.unity.*.plist
    ```
    
4. 專案資料夾不在上述範圍：`~/My project`、`~/My project (1)` 各 2.2 GB。要清的話只保留 `Assets`、`Packages`、`ProjectSettings`，`Library` 是可重建的快取：
    
    ```bash
    du -sh ~/My\ project/* | sort -hr
    ```
    
5. 驗證：`df -h /System/Volumes/Data`，預計釋放約 22 GB。

## 八、踩坑紀錄

|狀況|原因|正確做法|
|---|---|---|
|`df -h -d 1 ~` 沒輸出|`df` 不支援 `-d`，要用 `du`；錯誤又被 `2>/dev/null` 吞掉|用 `du -h -d 1`|
|`-exec ls -lh \;` 重複印同一個檔|少了 `{}`，`ls` 沒收到檔名，改列目前目錄|寫成 `-exec du -h {} +`|
|`-exec df -h {} +` 重複輸出同一行|`df` 查的是磁碟區，不是檔案|用 `du`|
|`sudo du h -d 1` 數字單位怪、結果混亂|`-h` 少了 `-`，`h` 被當成路徑|`du -h`|
|用 `~/Library` 查，想查的是 `/Library`|家目錄的 Library 與系統層的 `/Library` 是兩個地方|開頭是 `/`，沒有 `~`|
|`/Library` 算出 350 GB，超過整顆磁碟|`du` 跨進已掛載的映像，重複計算|加 `-x`，或看映像檔本體大小|
|`du` 總和 506 GB，`df` 只有 410 GB|APFS clone 與掛載映像被重複計算|`du` 只用來比相對大小，總量以 `df` 為準|
|`xcrun simctl` 找不到|沒有 Xcode，`xcode-select` 指向 Command Line Tools|改用手動流程（第六節）|
|刪了 Xcode 空間沒回來|檔案在垃圾桶裡|`du -sh ~/.Trash`，清空垃圾桶|
|查 `Unity\ Hun.app` 沒有結果|檔名打錯，加上 `2>/dev/null` 後錯誤被吞掉，看起來像「不存在」|查不到時先檢查拼字，或用 `ls /Applications \| grep -i unity` 模糊搜尋|
|清單漏掉 `Application Support/Unity`|我只列了 `UnityHub`，實際上兩個資料夾都存在|刪除前先用 `ls ... \| grep -i <名稱>` 看實際有哪些，再寫刪除指令|
|把「說已刪」當成「已刪」|使用者說 Xcode、Unity 都刪了，但 `ls` 顯示 Unity 編輯器還在|以指令輸出為準，不以口頭描述為準|

## 九、刪除前的安全習慣

- 先 `ls`、`du` 看內容，再刪。
- 路徑寫完整，`rm -rf` 不進垃圾桶，無法復原。
- 由程式管理的東西（Docker、lima、Unity Hub、Claude VM）用該程式的指令或介面刪。
- 重複檔案先用 `cmp` 確認內容相同再刪其中一份。
- 刪完用 `df -h` 驗證，而不是只看 `du`。