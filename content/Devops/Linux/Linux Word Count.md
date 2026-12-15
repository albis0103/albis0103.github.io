`wc`（word count）用於統計檔案或標準輸入的**行數、字數、位元組數、字元數**。

## 語法

```bash
wc [OPTION]... [FILE]...
```

未指定檔案或檔案為 `-` 時，從標準輸入（stdin）讀取。

## 預設輸出

```bash
$ wc test.txt
  12  85  520 test.txt
```

三個欄位依序為：**行數（newline 數）**、**字數**、**位元組數**、檔名。

## 常用選項

|選項|長選項|說明|
|---|---|---|
|`-l`|`--lines`|計算換行字元 `\n` 的數量|
|`-w`|`--words`|計算字數（以空白、Tab、換行分隔的非空白序列）|
|`-c`|`--bytes`|計算位元組數|
|`-m`|`--chars`|計算字元數（依 locale，多位元組字元算 1 個）|
|`-L`|`--max-line-length`|最長一行的顯示寬度|
||`--files0-from=F`|從檔案 F 讀取以 NUL 分隔的檔名清單|

輸出欄位順序固定為：lines → words → chars → bytes → max-line-length，與選項輸入順序無關。

## 技術細節

- **`-l` 計算的是 `\n` 數量**，不是「行數」。若檔案最後一行沒有換行字元，該行不會被計入。
    
    ```bash
    $ printf "a\nb" | wc -l1
    ```
    
- **`-c` 與 `-m` 的差異**：UTF-8 下中文字元佔 3 bytes。
    
    ```bash
    $ echo -n "中文" | wc -c6$ echo -n "中文" | wc -m2
    ```
    
    `-m` 的結果取決於 `LC_ALL`/`LANG`；在 `C` locale 下 `-m` 等同 `-c`。
- **`-w` 對中文無效**：中文之間沒有空白，`"你好世界"` 會被算成 1 個字。
- 多個檔案時，最後會額外輸出一行 `total` 總計。

## 常見用法

```bash
# 計算檔案行數
wc -l access.log

# 只要數字、不要檔名（從 stdin 讀）
wc -l < access.log

# 計算目錄下檔案數量
ls | wc -l

# 計算所有 .py 檔總行數
find . -name "*.py" -print0 | wc -l --files0-from=-

# 統計 log 中 ERROR 出現的行數
grep "ERROR" app.log | wc -l     # 等同 grep -c "ERROR" app.log

# 計算目前登入的使用者數
who | wc -l
```

## 注意

- `ls | wc -l` 遇到檔名含換行字元時會計數錯誤；精確計數應用 `find . -maxdepth 1 -type f -printf '.' | wc -c`。
- `wc` 屬於 GNU coreutils；macOS（BSD 版）不支援 `--files0-from` 等長選項，且輸出的空白對齊格式不同。