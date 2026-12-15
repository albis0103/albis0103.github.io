Git 分支整合常見的三種方式（也是 GitHub/GitLab PR 介面提供的三個選項）：

## 1. Merge（合併提交，`--no-ff`）

```bash
git checkout main
git merge --no-ff feature
```

- 建立一個 **merge commit**，它有兩個 parent：`main` 的 HEAD 和 `feature` 的 HEAD。
- feature 分支上的所有 commit 都保留原樣，包括 hash 與時間順序。
- 歷史呈非線性的 DAG，可以看出分支從哪裡分出、在哪裡合回。
- 補充：如果 `main` 在分支建立後沒有新 commit，預設的 `git merge` 會做 **fast-forward**，也就是直接移動指標，不產生 merge commit。加上 `--no-ff` 會強制產生 merge commit。

```
A---B---C---------M  (main)
         \       /
          D---E---F  (feature)
```

## 2. Squash Merge（壓縮合併）

```bash
git checkout main
git merge --squash feature
git commit -m "feat: ..."
```

- 把 feature 上所有變更的**最終 diff** 合成**一個新的 commit** 套到 `main`。
- 這個新 commit 只有一個 parent，Git 不會記錄它與 feature 分支的關聯。
- `main` 歷史保持線性且乾淨，但 feature 的細部 commit 歷史會遺失。
- 副作用：Git 不知道 feature 已經合併過，所以 `git branch --merged` 判斷不出來。若 feature 繼續開發後再次合併，容易產生重複衝突，通常合併後就刪除分支。

```
A---B---C---S  (main)   S = D+E+F 的變更
```

## 3. Rebase（變基後合併）

```bash
git checkout feature
git rebase main          # 將 D,E,F 重新套用到 main 最新 commit 之上
git checkout main
git merge --ff-only feature
```

- 把 feature 的每個 commit **逐一重放（replay）**到 `main` 頂端，產生新的 commit（D'、E'、F'）。內容相同，但 hash 不同，因為 parent 改變了。
- 最後以 fast-forward 合併，不產生 merge commit。
- 歷史完全線性，且保留每個獨立 commit。
- 風險：rebase 會**改寫歷史**。若分支已推送且有其他人基於它工作，rebase 後需要 `push --force`，會破壞他人的本地分支。原則是**不要 rebase 已公開共享的分支**。
- 互動式 `git rebase -i` 可在重放前先整理 commit，例如 squash、reword、drop。

```
A---B---C---D'---E'---F'  (main)
```

## 比較

|面向|Merge (--no-ff)|Squash|Rebase|
|---|---|---|---|
|產生 merge commit|是|否|否|
|保留個別 commit|是|否（合成一個）|是（hash 改變）|
|歷史形狀|非線性|線性|線性|
|改寫既有歷史|否|否（但丟失分支關聯）|是|
|衝突處理|一次解決|一次解決|每個 commit 可能各自解衝突|
|適用情境|需要保留分支脈絡、release 分支合回|PR 內 commit 雜亂，只要一個功能單位|想要線性歷史又保留細粒度 commit|

**選擇建議**：團隊多採用 squash 處理一般 feature PR，用 merge 處理長期分支（例如 release → main），rebase 則用於本地分支在提 PR 前同步 `main`。