**問題：`sudo echo "..." >> /etc/file` 仍然 Permission denied**

重導向 `>>` 是由目前的 shell（非 root）開檔，`sudo` 只提升 `echo` 的權限，所以開檔階段就失敗。

**解法：用 `tee` 讓 root 程序負責寫檔**

```bash
echo "export FOO=bar" | sudo tee -a /etc/profile.d/foo.sh
```

- `tee`：把 stdin 同時寫到檔案與 stdout
- `-a`（append）：附加，對應 `>>`；不加 `-a` 則覆寫，對應 `>`
- `sudo tee` 以 root 開檔，因此有寫入權限

**不想在畫面看到輸出**

```bash
echo "..." | sudo tee -a /etc/file > /dev/null
```

**同時寫入多個檔案**

```bash
echo "..." | sudo tee -a /etc/a.conf /etc/b.conf
```

**其他替代做法**

- `sudo sh -c 'echo "..." >> /etc/file'`：讓整段（含重導向）在 root shell 內執行。注意引號巢狀
- `sudo bash -c "echo ... >> /etc/file"`：同上
- `sudo -e /etc/file`（sudoedit）：用編輯器編輯，需手動修改

**搭配 `sudo !!` 的限制**

`sudo !!` 只對上一個指令的第一段加 sudo，管線後面的 `tee` 不會被提權，所以需要像上面那樣把 `sudo` 放在 `tee` 前面。