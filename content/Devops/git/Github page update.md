**切換步驟：**

bash

```bash
cd ~/quartz
rm -rf content
ln -s "/你的vault完整路徑" content
```

例如：

bash

```bash
ln -s "/Users/jason0103/Documents/你的Vault名稱" content
```

**建好之後確認一下：**

bash

```bash
ls -la content
```

應該會看到 `content -> /Users/jason0103/Documents/...`，代表連結成功。

**手動流程：**

bash

```bash
git add .
git status
```

先看 `git status`，確認新增的圖片有沒有被列在 `Changes to be committed`（綠色）。如果圖片沒出現在裡面，代表可能被 `.gitignore` 排除掉了，這步很重要先確認。

bash

```bash
git commit -m "add new images"
git push
```