**Ctrl+A / Ctrl+E：游標跳到行首 / 行尾**

這是 Readline 的 Emacs 模式預設綁定（Bash 預設啟用）。

- `Ctrl+A`（beginning-of-line）：游標移到行首
- `Ctrl+E`（end-of-line）：游標移到行尾

**典型用途**

```bash
$ systemctl restart nginx
# 想改成 sudo：Ctrl+A，輸入 "sudo "，Enter
```

**同組的游標移動**

- `Alt+B` / `Alt+F`：向前 / 向後移動一個單字
- `Ctrl+B` / `Ctrl+F`：向前 / 向後移動一個字元（等同 ← / →）
- `Ctrl+XX`：在行首與目前游標位置之間切換

**同組的編輯**

- `Ctrl+U`：刪除游標前至行首
- `Ctrl+K`：刪除游標後至行尾
- `Ctrl+W`：刪除游標前一個單字
- `Alt+D`：刪除游標後一個單字
- `Ctrl+Y`：貼上最近被 `Ctrl+U/K/W` 刪除的內容（kill ring）
- `Ctrl+_`：復原上一次編輯

**例外**

- 在 `tmux` 中，預設 prefix 就是 `Ctrl+B`，若 prefix 改成 `Ctrl+A`（GNU screen 風格），`Ctrl+A` 需連按兩次才會送到 shell
- 若啟用 vi 模式（`set -o vi`），改用 `Esc` 進入 command mode 後，用 `0` / `$` 跳行首 / 行尾