
## Rolling Update

**定義**：Deployment 的 `strategy.type: RollingUpdate`（預設）。Deployment controller 建立新的 ReplicaSet，逐步 scale up 新 RS、scale down 舊 RS，直到所有 Pod 為新版本。觸發條件是 `.spec.template` 變更（image、env、resources 等）；只改 `replicas` 不會觸發。

**控制參數**（`spec.strategy.rollingUpdate`）：

|參數|預設|意義|
|---|---|---|
|`maxSurge`|25%|更新期間可超出 `replicas` 的 Pod 數上限（百分比向上取整）|
|`maxUnavailable`|25%|更新期間不可用 Pod 數上限（百分比向下取整）|

兩者不可同時為 0。更新期間可用 Pod 數介於 `replicas - maxUnavailable` 與 `replicas + maxSurge` 之間。

**流程（replicas=4，預設值：surge=1、unavailable=1）**：

1. 建立新 RS，scale up 至 1 個新 Pod（總數 5）。
2. 新 Pod 通過 readiness probe 後，才計入 available；舊 RS scale down。
3. 重複直到新 RS = 4、舊 RS = 0。

**關鍵依賴**：

- **readinessProbe**：決定新 Pod 何時可接流量。沒設定的話，容器啟動即視為 Ready，會導致流量打到尚未就緒的 Pod。
- **`minReadySeconds`**：Pod Ready 後須持續此秒數才算 available。
- **`progressDeadlineSeconds`**（預設 600）：超過此時間仍無進展，Deployment condition 標記為 `ProgressDeadlineExceeded`。注意它只標記失敗，**不會自動 rollback**。
- **`terminationGracePeriodSeconds` / preStop**：舊 Pod 終止時的連線排空。

**零停機設計**：`maxUnavailable: 0` + `maxSurge: 1` 可保證更新期間可用容量不低於 `replicas`，代價是更新較慢且需要額外資源配額。

## Rollback

**機制**：每個 Pod template 版本對應一個 ReplicaSet，舊 RS 保留（`replicas=0`）作為 revision 歷史。Rollback 就是把 Deployment 的 `.spec.template` 還原為某 revision 的 template，然後以相同的 rolling update 流程切回去。因此 rollback 本身也是一次 rolling update，並會產生新的 revision 編號。

**保留數量**：`spec.revisionHistoryLimit`（預設 10）。設為 0 則無法 rollback。


# Example of Deployment rolling update and rollback

流程分四段：創建 → 正常更新 → 更新失敗並排查 → 回滾。以下以 Deployment `web`（container 名 `nginx`）為例。

## 0. 創建（前置）

```bash
kubectl create deploy web --image=nginx:1.25 --replcas=3
kubectl annotation deploy/web kubernetes.io/change-cause="inital nginx:1.25"
kubectl rollout status web
```

```
deployment "web" successfully rolled out
```

`kubectl create deployment` 會用 image 名稱當 container 名，所以 container 名是 `nginx`。可用下列指令確認：

```bash
kubectl get deploy web -o jsonpath='{.spec.template.spec.containsers[*].name}'
```

此時是 revision 1，有一個 RS 管 3 個 Pod。

## 1. 正常更新（nginx: 1.25 → 1.27）

```bash
kubectl set image deploy/web nginx=nginx:1.27
kubectl annotation deploy/web kubernetes.io/change-cause="bump to nginx:1.27"
kubectl rollout status deploy/web
```

```
Waiting for deployment "web" rollout to finish: 1 out of 3 new replicas have been updated...
Waiting for deployment "web" rollout to finish: 2 old replicas are pending termination...
deployment "web" successfully rolled out
```

`set image` 的格式是 `<container名>=<image>`，`nginx=` 指的是 container 名，不是 Deployment 名 `web`。

觀察新舊 ReplicaSet：

```bash
kubectl get rs -l app=web
```

```
NAME             DESIRED   CURRENT   READY
web-7d9c5b6f8    0         0         0      # 舊版 1.25，保留作為 revision 1
web-5f6b7c9d4    3         3         3      # 新版 1.27
```

更新途中執行會看到兩個 RS 的數字此消彼長，例如新 1/舊 3 → 新 1/舊 2 → 新 2/舊 2，直到新 3/舊 0。舊 RS 的 `replicas` 變成 0 但不刪除，這就是 rollback 的依據。

## 2. 更新失敗並排查（image tag 打錯）

```bash
kubectl set image deploy/web nginx=nginx:no-such-tag
kubetctl annotation deploy/web kubernetes.io/change-cause="bumps to no such tag" --overwrite
kubectl rollout status deploy/web
```

```
Waiting for deployment "web" rollout to finish: 1 out of 3 new replicas have been updated...
```

這裡會一直卡住（`status` 會阻塞，按 Ctrl+C 離開，或加 `--timeout=60s`）。排查順序：

```bash
kubectl get rs deploy/web -l app=web
```

```
NAME             DESIRED   CURRENT   READY
web-5f6b7c9d4    3         3         3      # 1.27，仍在服務
web-8a1c2d3e5    1         1         0      # 壞版本，卡在 1 個 Pod
```

```bash
kubectl get pods -l app=web
```

```
web-8a1c2d3e5-xxxxx   0/1   ImagePullBackOff   0   1m
web-5f6b7c9d4-aaaaa   1/1   Running            0   5m
web-5f6b7c9d4-bbbbb   1/1   Running            0   5m
web-5f6b7c9d4-ccccc   1/1   Running            0   5m
```

```bash
kubectl describe pod web-8a1c2d3e5-xxxxx  
# Events 區段會顯示 manifest unknown / not found
```

**為什麼服務沒掛**：預設 `maxUnavailable` 是 25%，3 個副本向下取整為 0，所以舊 Pod 不能被縮減。`maxSurge` 25% 向上取整為 1，因此只會多開 1 個新 Pod。新 Pod 無法 Ready，舊 Pod 就全部保留。這就是 rolling update 的保護機制。

## 3. 回滾

先確認要回到哪個版本：

```bash
kubectl rollout history deploy/web
```

```
REVISION  CHANGE-CAUSE
1         initial nginx:1.25
2         bump to nginx:1.27
3         bump to no-such-tag
```

```bash
kubectl rollout history deploy/web --revision=2
# 看該版的完整 Pod template，確認 image 是 1.27
```

回滾：

```bash
kubectl rollout undo deploy/web                     # 回上一版（revision 2）
# 或指定版本： 
kubectl rollout undo deploy/web --to-revision=2
kubectl rollout status deploy/web
```

```
deployment "web" successfully rolled out
```

回滾後再看歷史：
```bash
kubectl rollout history deploy/web
```

```
REVISION  CHANGE-CAUSE
1         initial nginx:1.25
3         bump to no-such-tag
4         bump to nginx:1.27
```

`undo` 本身也是一次 rolling update：把 revision 2 的 template 複製成新的 revision 4，原本的 2 就從清單中消失。所以回滾後 revision 編號不會倒退。

## 4. pause / resume（一次改多個欄位）

直接連續改兩次（改欄位 `image` 跟 `resources`）會觸發兩次 rollout。先暫停就能合併成一次：

```bash
kubectl rollout pause deploy/web
kubectl set image deploy/web nginx=nginx1.27.1
kubectl set resource deploy/web -c nginx --limit=cpu=500m,memory=250Mi
kubectl rollout resume deploy/web
kubectl rollout status deploy/web
```

暫停期間 `rollout undo` 不會生效，需先 `resume`。

## 5. restart（template 沒變也要重建 Pod）

```bash
kubectl rollout restart deploy/web
```

適用情境：ConfigMap/Secret 內容改了，但 Pod 以環境變數方式讀取，需要重啟才會生效。它會在 Pod template 加上 `kubectl.kubernetes.io/restartedAt` annotation，使 template 變動而觸發一次標準的 rolling update。

## 指令對照

|階段|指令|用途|
|---|---|---|
|創建|`create deployment` / `apply -f`|建立 Deployment|
|更新|`set image`、`pause/resume`、`restart`|變更 Pod template|
|記錄|`annotate ... change-cause`|讓 history 有說明|
|觀察|`rollout status`、`get rs`、`get pods`|看進度與 RS 變化|
|排查|`describe pod`、`rollout history --revision=N`|找失敗原因、比對版本內容|
|回滾|`rollout undo [--to-revision=N]`|還原 template|

你可以在 minikube 或 kind 上照這個順序實際跑一遍，步驟 2 的 `get rs` 與 `get pods` 輸出最值得親眼看，因為考試的排查題幾乎都是這個樣子。