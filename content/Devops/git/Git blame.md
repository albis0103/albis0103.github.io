`git blame` 用來檢查檔案中每行最後一次被修改的 `commit`、作者、時間，追查code

##### 用法
```bash
git blame path/to/file
```
output : 
```bash
^a1b2c3d (Alice 2026-03-02 14:21:08 +0800  1) import os
f4e5d6c7 (Bob   2026-10-15 09:03:44 +0800  2) def main():
```
每行包含：commit hash、作者、時間、行號、內容。開頭的 `^` 表示該行來自 repo 的 root commit（歷史起點）。### 常用選項

|選項|作用|
|---|---|
|`-L 10,20`|只看第 10–20 行|
|`-L :funcName`|只看某個函式（依語言語法偵測範圍）|
|`-w`|忽略空白變更，避免縮排調整蓋掉真正的作者|
|`-M`|偵測同一檔案內**移動**的行，歸屬回原始 commit|
|`-C`|偵測從**其他檔案**複製／搬移過來的行（可重複 `-C -C -C` 提高搜尋範圍）|
|`-e`|顯示作者 email|
|`--since=<date>`|忽略早於該日期的 commit|
|`<rev> -- file`|從指定 commit 往前追溯，例如 `git blame v1.0 -- file`|
|`--ignore-rev <sha>`|在歸屬計算中略過特定 commit|
|`--ignore-revs-file <file>`|略過檔案中列出的一批 commit|

### 忽略格式化類 commit

大規模 reformat（如套用 Prettier、Black）會讓所有行都歸屬到該 commit。可在 repo 根目錄建立 `.git-blame-ignore-revs`，列出這些 commit hash，然後設定：

bash

```bash
git config blame.ignoreRevsFile .git-blame-ignore-revs
```

GitHub 會自動讀取此檔名，網頁版 blame 也會套用。

### 典型追查流程
1. `git blame -w -M -C file` 找到某行對應 commit
2. `git show <commit>` 查看完整變更與 commit message
3. 若 commit 只是搬移或格式化，從 parent 繼續追朔：`git blame <commit>^ -- file` 

### 相關指令

- `git log -L :funcName:file`：顯示某函式或行範圍的**完整演變歷史**，比單次 blame 更完整。
- `git log -S "字串"`（pickaxe）：找出字串數量發生變化的 commit，適合追查某段程式碼是何時被加入或刪除。
- `git bisect`：用於定位引入 bug 的 commit，與 blame 互補。