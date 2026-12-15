**Ctrl+R：反向增量搜尋歷史指令（reverse-i-search）**

- `Ctrl+R`：進入搜尋，輸入關鍵字，即時比對最近一筆符合的歷史指令
- 再按 `Ctrl+R`：跳到更早一筆符合的
- `Enter`：直接執行該指令
- `Tab` 或 `→`：把指令放進命令列但不執行，可先編輯
- `Ctrl+G` 或 `Esc`：取消，回到原本輸入
- `Ctrl+S`：往較新的方向搜尋。多數終端機會先被流量控制攔截，需先執行 `stty -ixon` 才能用

**相關技巧**

- `history | grep 關鍵字`：列出所有符合的歷史指令
- `!!`：重跑上一個指令。常用 `sudo !!`[[History expansion (sudo !!)]]
- `!$`：上一個指令的最後一個參數 [[上個指令最後參數 (Alt+.) (!$)]]
- `!n`：執行 history 中第 n 號指令
- `Ctrl+A` / `Ctrl+E`：游標移到行首 / 行尾 [[行首行尾 （Ctrl + A , Ctrl + E）]]
- `Ctrl+W`：刪除游標前一個單字
- `Ctrl+U` / `Ctrl+K`：刪除游標前 / 後整段 [[Kill and Yank 剪下與貼上 (Ctrl + U, Ctrl + Y)]]
- `Ctrl+L`：清除畫面
- `Ctrl+Z`/`fg`：暫停與恢復操作[[暫停與恢復工作 (Ctrl+Z, fg)]]