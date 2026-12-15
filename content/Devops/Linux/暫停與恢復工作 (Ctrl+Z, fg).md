**Ctrl+Z / fg：暫停前景工作並於稍後恢復（job control）**

- `Ctrl+Z`：終端機送出 `SIGTSTP`，暫停目前前景程序並放入背景（狀態 Stopped）
- `fg`：把工作帶回前景並繼續執行
- `bg`：讓已暫停的工作在背景繼續執行

**典型用法**

```bash
$ vim config.yml
<Ctrl+Z>
[1]+  Stopped                 vim config.yml
$ ls /etc/nginx               # 先處理別的事
$ fg                          # 回到 vim，編輯狀態保留
```

**管理多個工作**

- `jobs`：列出目前 shell 的工作與編號（`-l` 同時顯示 PID）
- `fg %2`：把工作 2 帶回前景
- `bg %1`：讓工作 1 在背景繼續
- `kill %1`：終止工作 1
- `%%` 或 `%+`：目前工作；`%-`：前一個工作

**暫停後想讓它在背景跑**

```bash
$ ./long_task.sh
<Ctrl+Z>
$ bg                # 在背景繼續
$ disown -h %1      # 關閉終端機後不送 SIGHUP，程序可繼續存活
```

**限制**

- 工作只屬於目前 shell，關閉終端機時預設會送 `SIGHUP` 終止
- 需要長期存活或可重新連線，改用 `tmux` / `screen`，或 `nohup cmd &`
- `Ctrl+Z` 不等於結束：忘記的 Stopped 工作會持續佔用資源，退出 shell 時 Bash 會提示 `There are stopped jobs`
- 與 `Ctrl+C`（`SIGINT`，終止）、`Ctrl+\`（`SIGQUIT`）、`Ctrl+D`（EOF，在空行時結束 shell）不同