```bash
$> apt update
Could not open lock file ... (permission denied)
$> sudo !!
```
`!!` 是 history expansion，會在執行前被替換成上一個指令的完整文字。shell 會先印出展開後的指令再執行。