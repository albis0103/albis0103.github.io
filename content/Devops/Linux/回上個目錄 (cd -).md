**`cd -`：切換回上一個工作目錄**

shell 會維護 `$OLDPWD`，`cd -` 等同於 `cd "$OLDPWD"`，並印出切換後的路徑。

```bash
$ pwd
/var/log
$ cd ~/projects/demo
$ cd -
/var/log
$ cd -
/home/user/projects/demo   # 再按一次會回來，兩個目錄之間來回切換
```

**限制**

- 只記一層：連續 `cd -` 只會在最近兩個目錄間跳動
- 每個 shell session 各自維護 `$OLDPWD`，新開終端機時為空，會報 `OLDPWD not set`

**需要多層歷史時：目錄堆疊**

- `pushd 目錄`：切換並把目前目錄壓入堆疊
- `popd`：彈出堆疊頂端並切換過去
- `dirs -v`：列出堆疊，附編號
- `cd ~2`：切換到堆疊中編號 2 的目錄（`~N` 指堆疊項目）

**相關**

- `cd`（無參數）或 `cd ~`：回家目錄
- `cd -P 路徑`：解析 symlink，切換到實體路徑
- `shopt -s autocd`：直接輸入目錄名稱即可切換，不需 `cd`
- `shopt -s cdspell`：自動修正 `cd` 時的輕微拼字錯誤