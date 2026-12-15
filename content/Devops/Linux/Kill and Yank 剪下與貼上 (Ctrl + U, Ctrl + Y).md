**Ctrl+U / Ctrl+Y：剪下與貼上（kill / yank）**

- `Ctrl+U`（unix-line-discard）：刪除游標前至行首的內容，並存入 kill ring
- `Ctrl+Y`（yank）：把 kill ring 最近一筆貼回游標處

**典型用法：暫時插入另一個指令**

```bash
$ docker run -d --name web nginx     # 輸入到一半，發現要先確認某個東西
<Ctrl+U>                              # 整行存起來、命令列清空
$ docker ps                           # 先執行別的指令
<Ctrl+Y>                              # 貼回剛才的內容，繼續編輯
```

**kill ring 特性**

- 連續的 kill 指令（如 `Ctrl+W` 接 `Ctrl+W`）會合併成同一筆
- `Alt+Y`：在 `Ctrl+Y` 之後按，輪替貼上更早的 kill 內容
- 一般的 `Backspace` / `Delete` 不進 kill ring，只有 `Ctrl+U/K/W`、`Alt+D`、`Alt+Backspace` 會

**Kill 指令對照**

- `Ctrl+U`：游標前至行首
- `Ctrl+K`：游標後至行尾
- `Ctrl+W`：游標前一個單字（以空白分隔）
- `Alt+D`：游標後一個單字
- `Alt+Backspace`：游標前一個單字（以非字母數字分隔）

**注意**

- zsh 的 `Ctrl+U` 預設是清除整行（不分游標位置），行為與 Bash 略有差異
- kill ring 只在目前 shell 內有效，與系統剪貼簿無關