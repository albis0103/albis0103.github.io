**Brace expansion：`{1..10}`**

你輸入的是全形括號 `｛ ｝`，Bash 不會識別，會被當成普通字元。需使用半形 `{1..10}`。

```bash
$ echo {1..10}
1 2 3 4 5 6 7 8 9 10
```

Brace expansion 在 shell 解析階段展開，發生在變數展開與 glob 之前。

**序列**

- `{1..10}`：整數序列
- `{10..1}`：遞減
- `{1..10..2}`：步進 2 → 1 3 5 7 9（Bash 4+）
- `{01..10}`：補零 → 01 02 … 10
- `{a..e}`：字元序列 → a b c d e

**列舉**

- `{a,b,c}`：逗號分隔，不限於序列
- `file.{txt,bak}`：展開為 `file.txt file.bak`
- `{a,b}{1,2}`：笛卡兒積 → a1 a2 b1 b2

**常用情境**

```bash
mkdir -p proj/{src,tests,docs}      # 一次建立多個目錄
touch log_{01..10}.txt              # 批次建檔
cp config.yml{,.bak}                # 備份：cp config.yml config.yml.bak
mv name.{txt,md}                    # 改副檔名
```

**限制**

- 大括號內不能含變數範圍：`{1..$n}` 無效，因為 brace expansion 先於變數展開。改用 `seq 1 "$n"` 或 `for ((i=1; i<=n; i++))`
- 逗號或 `..` 必須存在，否則 `{abc}` 原樣保留
- 含空白需用跳脫或引號包住，否則會被拆成多個詞