```
解鎖 bootloader（通常會清除裝置、留下解鎖旗標）
   ↓
刷入 Magisk 之類的工具，patch 過的 boot image
   ↓
取得 root 權限（SELinux policy 被放寬或繞過）
   ↓
frida-server 才能合法對任意行程下 ptrace
   ↓
才能 inline hook Camera2 API 的回呼函式
```
# boot image 是什麼

**boot image（開機映像檔，通常叫 boot.img）** 是 Android 裝置分割區中的一塊，負責「開機最早期」的工作。它不是整個系統，主要裝的是兩樣東西：

1. **Kernel（Linux 核心）** — 真正跟硬體溝通的作業系統核心。
2. **ramdisk / init** — 開機時最先掛載的一小塊根檔案系統，裡面有 `init` 程序和一堆啟動腳本、SELinux policy 設定等。開機流程就是從這裡接手，再去掛載真正的 `/system`、`/data`。

換句話說，boot image = 核心 + 開機初始環境。它決定了「系統起來的那一瞬間，用什麼規則在跑」。

# 為什麼流程裡要 patch 它

你貼的那串，核心邏輯是「要在系統最底層插進一個有特權的東西」。逐步對應：

- **解鎖 bootloader** — bootloader 預設只准開機「原廠簽章過」的 boot image。不解鎖，你改過的 boot.img 根本刷不進去、開不了機。解鎖後它才肯載入未簽章（或自簽）的映像，代價是清空資料 + 留下解鎖旗標（安全機制，防止偷改後使用者不知情）。
    
- **patch 過的 boot image** — Magisk 的做法是：把原廠 boot.img 拿出來，在它的 ramdisk / init 流程裡「注入」自己的啟動程式。開機時 Magisk 會搶在系統正常啟動前執行，建立 root 環境。所以「patched boot image」就是：原廠 boot.img + Magisk 的鉤子。
    
- **取得 root** — 因為 Magisk 跑在那麼早的階段、又在 init 層，它能放寬或繞過 SELinux policy（SELinux 就是前面提到放在 ramdisk 裡的強制存取控制規則），於是後續程序才可能拿到 root。
    
- **frida-server 才能 ptrace** — `ptrace` 是 Linux 用來「附加到別的行程、讀寫它記憶體」的系統呼叫（偵錯器就靠它）。要對「任意」行程 ptrace，需要 root 或被 SELinux 放行，所以前面那一串都是在鋪路。
    
- **inline hook Camera2** — 有了能 ptrace 任意行程的 frida-server，就能把目標 App 的 Camera2 API 回呼函式在記憶體裡動態改寫（inline hook），攔截/竄改相機資料流。
    

# 一句話總結

整條鏈就是：**解鎖 → 改 boot image 塞進 Magisk → 拿 root → frida 能 ptrace → 能 hook App**。boot image 是這裡的關鍵槓桿，因為它是少數「開機最早、權限最高」且能被替換的地方，改它等於在系統地基動手腳。

需要的話我可以畫一張分割區結構圖（boot / system / vendor / data 各放什麼），或講 Magisk 近年改用的 `init_boot` 分割區跟舊版 boot.img 差在哪。