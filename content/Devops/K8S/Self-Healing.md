
## 核心原理

K8s 是**宣告式**系統。使用者在 `spec` 宣告 desired state，各 controller 以 **reconciliation loop** 持續比對 desired 與 actual state，有差異就修正。

## 一、Container 層（kubelet）

- 容器被 probe 判定不健康時，`kubelet `依 `restartPolicy`（`Always `/ `OnFailure` / `Never`）在**同一個 Pod 內**重啟容器。
- `CrashLoopBackOff`:重啟間間隔採指數退避（10s → 20s → … 上限 5 分鐘）。容器穩定運行 10 分鐘後重置。
- Heartbeat的三種 probe：
    - **liveness**：檢查**容器活著**（TCP 80）失敗則依`restartPolicy`重啟容器。
    - **readiness**：檢查**接收請求**（HTTP）失敗則從 Service  EndpointSlice 移除，不重啟。
    - **startup**：檢查是否**成功啟用**，成功前停用前兩者，用於啟動慢的應用。

## 二、Pod 層（Workload controller）

Pod 被刪除或進入 `Failed` phase（如 eviction，或 `restartPolicy: Never` 時容器失敗）時：

1. `kubelet` 檢測到 pod 異常，通知 API Server 刪 pod，pod status 變成 `Failed`
2. ReplicaSet controller 的 **Informer**（list-watch）收到 Update 或 Delete 事件。![[Pasted image 20261212112511.png]]
	- List: 全量拉取目前資源 Snapshot
	- Watch: 建立 HTTP 長連線監聽狀態
3. 事件 handler 把 ReplicaSet 的 key 放入 **workqueue**，worker 取出後執行 `syncReplicaSet`。
4. ReplicaSet Controller計算 **active pods**
5. active 數量小於 `spec.replicas` 時，向 API Server 建立新 Pod。
6. **Scheduler** 綁定 node，**kubelet** 啟動容器。新 Pod 的名稱、UID、IP 都是新的（`pending`）。

## 三、Node 層（Node lifecycle controller）

1. node 超過 `node-monitor-grace-period`（預設 **40s**）沒有 heartbeat，被標為 `NotReady`。
2. 該 node 上所有 Pod 的 `Ready` condition 被設為 False，Pod 從 Service endpoints 移除，流量不再導入。
3. node 被加上 `not-ready` 或 `unreachable` 的 `NoExecute` taint。Pod 預設容忍 **300** 秒（`tolerationSeconds`）。
4. 超時後 Pod 被標記刪除，進入第二層的流程，在其他 node 重建。
**Controller 難以區分是 Node 掛了還是網路中斷**：所以 `tolerantionSeconds=300` 
##### Pod split Brain
**情境**：Pod A 跑在 node-1，control plane 在別處。node-1 與 control plane 之間的網路斷了，但 node-1 本身沒壞，可能導致寫入不一致。

**時間線**

1. **t=0**：網路分區。`kubelet `無法回報 heartbeat，**但 Pod A 仍在 node-1 上正常運行**，繼續處理請求。
2. **t=40s**：control plane 沒收到 heartbeat，把 node-1 標為 `NotReady`，並加上 `NoExecute` taint。
3. **t=340s**（40s + 300s toleration）：Pod A 被 control plane 標記刪除。
4. **之後，網路恢復**：ReplicaSet controller 看到 Pod 數量不足，在 node-2 建立 **Pod A'**。

**問題點：出站寫入**
Pod A 雖然接受不到 Service 流量，但Pod A 對外部 DB 或共享儲存的連線還在，A 與 A' 同時寫入會資料不一致。這與 control plane 完全無關。

##### Probe 範例
```yaml
livenessProbe: 
  httpGet: { path: /healthz, port: 8080}
  initalDelaySecond: 10
  failtureThreshold: 3
readnessProbe: 
  httpGet: { path: /ready, port: 8080}
  periodSeconds: 5
```

#### Example: Deployment `web`（3 個副本，`limits.memory: 128Mi`）
##### Case 1: Container OOM 反覆崩潰（Container Layer）
1. 發現異常: pod 正在重啟
```bash
kubectl get rs -l app=web
```

```
NAME             DESIRED   CURRENT   READY   AGE
web-6c8d7f9b5    3         3         3       10m     # 舊版 nginx，仍在服務
web-9f8e6d7c4    1         1         0       90s     # 新版，卡在 1 個 Pod
```

```bash
kubectl get pod -l app-web
```

```
NAME                  READY  STATUS             RESTARTS      AGE
web-6c8d7f9b5-4kq7p   1/1    Running            0             10m
web-6c8d7f9b5-9xm2d   1/1    Running            0             10m
web-6c8d7f9b5-tn5vh   1/1    Running            0             10m
web-9f8e6d7c4-z6w8c   0/1    CrashLoopBackOff   3 (21s ago)   90s
```

用 `-w` 觀察退避節奏（約 10s、20s、40s 遞增）：
```bash
kubectl get pod web-9f8e6d7c4-z6w8c -w
```

```
web-9f8e6d7c4-z6w8c   0/1   ContainerCreating   0             0s
web-9f8e6d7c4-z6w8c   0/1   OOMKilled           0             9s
web-9f8e6d7c4-z6w8c   0/1   CrashLoopBackOff    0             10s
web-9f8e6d7c4-z6w8c   0/1   OOMKilled           1 (13s ago)   25s
web-9f8e6d7c4-z6w8c   0/1   CrashLoopBackOff    1 (1s ago)    26s
web-9f8e6d7c4-z6w8c   0/1   OOMKilled           2 (24s ago)   48s
```

這是**同一個 Pod**（名稱 `z6w8c` 不變）在被 `kubelet `原地重啟，`RESTARTS` 持續增加，ReplicaSet 沒有介入。

2. 查原因：`OOMKilled` + `137` 表示記憶體超過 limit

```bash
kubectl descebie pod web-9f8e6d7c4-z6w8c
```

```
Containers:
  app:
    Image:          python:3.12-slim
    State:          Waiting
      Reason:       CrashLoopBackOff
    Last State:     Terminated
      Reason:       OOMKilled
      Exit Code:    137
      Started:      Sat, 12 Dec 2026 12:10:21 +0800
      Finished:     Sat, 12 Dec 2026 12:10:22 +0800
    Ready:          False
    Restart Count:  4
    Limits:
      memory:  128Mi
    ....
```
`OOM Killed` + 137 是問題主因

- 看 log: `--previous` 看到的是剛重啟的容器
```bash
kubectl logs web-9f8e6d7c4-z6w8c --previous
```

```
allocating 200MiB
```
只有一行，**沒有任何錯誤訊息**。OOMKilled 是核心直接 SIGKILL，程式沒機會寫 log

**結論**`Limits: memory 128Mi` 對照 log 中配置的 200MiB，就是超限。

3. 看一眼 events 時間順序
```bash
kubetctl get events --sort-by=.lastTimestamp
```

```
LAST SEEN  TYPE     REASON              OBJECT                       MESSAGE
3m         Normal   ScalingReplicaSet   deployment/web               Scaled up ..
3m         Normal   SuccessfulCreate    replicaset/web-9f8e6d7c4     Created ...
3m         Normal   Scheduled           pod/web-9f8e6d7c4-z6w8c      Successfully assigned default/web-9f8e6d7c4-z6w8c to kind-worker
2m         Normal   Started             pod/web-9f8e6d7c4-z6w8c      Started ..
10s        Warning  BackOff             pod/web-9f8e6d7c4-z6w8c      Back-off ...
```

4. 修復
```bash
kubectl set resources deploy/web -c app --limit=memory=256Mi
kubectl annotation deploy/web kubernetes.io/change-cause="raise memory"
kubectl rollout status deploy/web
```

```
Waiting for deployment "web" rollout to finish: 1 out of 3 new replicas have been updated...
Waiting for deployment "web" rollout to finish: 1 old replicas are pending termination...
deployment "web" successfully rolled out
```

```bash
kubectl get rs -l app=web
```

```
NAME             DESIRED   CURRENT   READY
web-6c8d7f9b5    0         0         0      # revision 1
web-9f8e6d7c4    0         0         0      # revision 2（壞版本）
web-5b7d6f9c8    3         3         3      # revision 3（修復後）
```

```bash
kubectl rollout history deploy/web
```

```
REVISION  CHANGE-CAUSE
1         initial nginx:1.27
2         python OOM test
3         raise memory limit to 256Mi
```
不想調高 limit 也可以 `kubectl rollout undo deploy/web --to-revision=1`

##### Case 2: Node 故障
1. 發現異常（$t\approx 40$ ）
```bash
kubectl get pod -l app=web -o wide
```

```
NAME                  READY  STATUS   RESTARTS  NODE
web-6c8d7f9b5-4kq7p   0/1    Running  0         worker-1    
web-6c8d7f9b5-9xm2d   0/1    Running  0         worker-1
web-6c8d7f9b5-tn5vh   1/1    Running  0         worker-2
```
 沒有 Ready 但顯示 Running，`STATUS` 仍是 `Running` 是因為 control plane 不知道容器的真實狀態，只知道 `Ready` condition 被設為 False。
- 確認流量是否被刪除
```bash
kubectl get endpointslice -l kubernetes.io/service-name=web
```

```
NAME                  READY   STATUS    RESTARTS   AGE   IP           NODE       NOMINATED NODE   READINESS GATES
web-6c8d7f9b5-4kq7p   0/1     Running   0          5m    10.244.1.5   worker-1   <none>           <none>
web-6c8d7f9b5-9xm2d   0/1     Running   0          5m    10.244.1.6   worker-1   <none>           <none>
web-6c8d7f9b5-tn5vh   1/1     Running   0          5m    10.244.2.4   worker-2   <none>           <none>
```

**觀察**：此時 Pod 物件與副本數沒變，但 Service 已只導向 worker-2。


2. 排查

- 共同點都在 `Node 1`
```bach
kubectl describe node worker-1
```

```
Taints:             node.kubernetes.io/unreachable:NoExecute     node.kubernetes.io/unreachable:NoSchedule
Conditions:
  Type             Status    Reason              Message
  Ready            Unknown   NodeStatusUnknown   Kubelet stopped posting node status.
  MemoryPressure   Unknown   NodeStatusUnknown   Kubelet stopped posting node status.
  DiskPressure     Unknown   NodeStatusUnknown   Kubelet stopped posting node status.
Events:
  Normal  NodeNotReady  1m  node-controller  Node worker-1 status is now: NodeNotReady
```

- `Unknown` 代表「沒收到回報」，不代表「確認壞了」。
- `NoSchedule`：新 Pod 不會排到這裡。
- `NoExecute`：開始倒數，容忍時間到就驅逐。

- 看 Heartbeat
```bash
kubectl get lease worker-1 -n kube-node-lease -o jsonpath='{.spec.renewTime}'
```

```
2026-12-12T04:40:08.000000Z       # 30 秒後再查，值不變
```
##### note 背景：Node Lease

每個節點在 `kube-node-lease` namespace 裡都有一個**與節點同名的 Lease 物件**。節點上的 kubelet 會定期（預設約每 10 秒）更新這個物件的 `renewTime`，作為心跳（heartbeat）。

node-lifecycle-controller 就是看這個時間判斷節點是否存活。如果 `renewTime` 長時間沒更新（預設超過 40 秒的 `node-monitor-grace-period`），節點會被標記為 `NotReady`（Ready condition 變 `Unknown`）。

3. 連進 node 排查
```bash
ssh worker-1
```
- 如果 ssh 連不上，可能 Node 整個當機或壞掉
4. $t\approx 340s$
NotReady（t≈40s）起算 300 秒（Pod 的 `tolerationSeconds` 預設值，由 `DefaultTolerationSeconds` admission 注入）：
```bash
kubectl get pod -l app=web -o wide -w
```

```
web-6c8d7f9b5-4kq7p   0/1   Running       0   6m   10.244.1.5   worker-1
web-6c8d7f9b5-4kq7p   0/1   Terminating   0   6m   10.244.1.5   worker-1
web-6c8d7f9b5-9xm2d   0/1   Terminating   0   6m   10.244.1.6   worker-1
web-6c8d7f9b5-c8d2m   0/1   Pending       0   0s   <none>       <none>
web-6c8d7f9b5-f6g1r   0/1   Pending       0   0s   <none>       <none>
web-6c8d7f9b5-c8d2m   1/1   Running       0   4s   10.244.2.5   worker-2
web-6c8d7f9b5-f6g1r   1/1   Running       0   4s   10.244.2.6   worker-2
```

```bash
kubectl get events --sort-by=.lastTimestamp
```

```
LAST SEEN  TYPE    REASON                OBJECT                    MESSAGE
5m5s       Normal  NodeNotReady          node/worker-1             Node worker-1 status is now: NodeNotReady
5m5s       Normal  NodeNotReady          pod/web-6c8d7f9b5-4kq7p   Node is not ready
5s         Normal  TaintManagerEviction  pod/web-6c8d7f9b5-4kq7p   Marking for deletion Pod default/web-6c8d7f9b5-4kq7p
4s         Normal  SuccessfulCreate      replicaset/web-6c8d7f9b5  Created pod: web-6c8d7f9b5-c8d2m
3s         Normal  Scheduled             pod/web-6c8d7f9b5-c8d2m   Successfully assigned default/web-6c8d7f9b5-c8d2m to worker-2
```
**觀察**
- 舊 Pod **永遠停在 `Terminating`**：它需要 worker-1 的 kubelet 確認容器已停並回報，而 node 已死。
- 兩組事件相差約 5 分鐘，就是容忍時間。
4. 驗證 Container 跟 Node 是不是一起死了
```bash
curl --max-time 3 http://10.244.1.5
```
- time out 可能死了

5. 發現 Node 回來 or 永久消失
- node 復活
```bash
kubectl get nodes -w
```

```
worker-1   NotReady   <none>   v1.31.2
worker-1   Ready      <none>   v1.31.2
```

```bash
kubectl get pod -l app=web -o wide
```

```
NAME                  READY  STATUS   RESTARTS  NODE
web-6c8d7f9b5-c8d2m   1/1    Running  0         worker-2
web-6c8d7f9b5-f6g1r   1/1    Running  0         worker-2
web-6c8d7f9b5-tn5vh   1/1    Running  0         worker-2
```

舊 Pod 已被標記刪除，便清除它們，`Terminating` 消失。**新 Pod 不會自動搬回**，3 個副本都在 worker-2；要重新分散可用 `kubectl rollout restart deploy/web`。

- node 永久消失
`Terminating` Pod 會一直殘留。確認 node 確實已死或已隔離後，有三種做法：
```bash
# 方法一：刪除 node 物件，PodGC 會清掉綁在該 node 上的孤兒 Pod
kubectl delete node worker-1
# 方法二：強制刪除單一 Pod（只刪 API 物件，不保證容器已停）
kubectl delete pod web-6c8d7f9b5-4kq7p --force --grace-period=0
# 方法三（1.28 起 GA，非優雅關機）：標記 node 為 out-of-service
kubectl taint node worker-1 node.kubernetes.io/out-of-service=nodeshutdown::NoExecute
```

```
node/worker-1 tainted
```

方法三會讓系統強制刪除該 node 上的 Pod，並**立即**卸載其 volume。**前提是你已確認該 node 真的關機**，否則等於製造 split brain。node 回來後要移除 taint：