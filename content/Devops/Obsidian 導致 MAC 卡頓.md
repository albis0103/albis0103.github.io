### 1. 找出誰佔 CPU
```bash
$> top
```

![[Pasted image 20261217104319.png]]
發現是 Obsidian Helper（PID 92742）子 Process，佔了502%

### 2. 確認他是什麼
```bash
$> ps -ww -o command=-p 92745
```

![[Pasted image 20261217104657.png]]

看 `ps -ww` 印出的那一長串指令，裡面有兩處直接寫明：

```
.../Obsidian Helper (Renderer).app/.../Obsidian Helper (Renderer)  --type=renderer  ...
```

- 執行檔是在 Obsidian 程式包裡面 `Obsidian.app/Contents/Frameworks/Obsidian Helper (Renderer).app`
- 程式名稱是 `Obsidian Helper (Renderer)`
- 啟動參數是 `--type=renderer`

```bash
$> ps -o pid,ppid,etime,command -p 92745
```

```
  PID  PPID  ELAPSED   COMMAND
92742     1  19:10:16  /private/var/folders/.../T/AppTranslocation/7FADCE2C-
        ↑                                      ↑
     證據 1                                  證據 2
```

觀察到：
- 是殘留 process，因為 `PPID`是1，主程式不在他還在跑
```bash
正常狀態
launchd (PID 1)
 └─ Obsidian 主程式 (PID X)
     └─ renderer (PID 92742, PPID X)

主程式結束後
launchd (PID 1)
 └─ renderer (PID 92742, PPID 1)   ← 你看到的狀態
```
- 不是正常位置執行，路徑含有 `AppTranslocation`

### Solution

```bash
$> kill -9 92742
$> ps -p 92742
```

然後把 obsidian 移到 application，先找 "Obsidian.app" 在哪
```bash
find /Applications ~/Applications ~/Desktop /Volumes -name "Obsidian.app" -type d -prune 2>/dev/null
```
- `-type d`：`.app` 實際上是資料夾。
- `-prune`：找到後不再往裡面掃。
- `2>/dev/null`：隱藏「沒有權限」的錯誤訊息。
發現有兩份 Obsidian.app
```
/Applications/Obsidian.app                       ← 正常安裝的那份
/Volumes/Obsidian 1.12.7-universal/Obsidian.app  ← 安裝映像裡的那份
```

關掉 Obisidian.app `cmd+Q` 並卸載掛載點
```bash
hdiutil detach "/Volumes/Obsidian 1.12.7-universal"
```
開啟 `Applications/`的下的
```bash
open /Applications/Obsidian.app
```
