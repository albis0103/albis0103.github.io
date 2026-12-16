#### 基礎通用查詢
- 查詢欄位定義：`kubectl explain <resource>.<path> [--recursive]`
	- ex. `kubectl explain deploy.spec.stategy.rollingUpdate`
- 產生 YAML 骨架：`kubectl create deploy app --image=nginx --dry-run=client -o yaml` [[快速產生 yaml 骨架]]

- **指令速查**：[https://kubernetes.io/docs/reference/kubectl/quick-reference/](https://kubernetes.io/docs/reference/kubectl/quick-reference/)
- **API 欄位完整規格**：[https://kubernetes.io/docs/reference/kubernetes-api/](https://kubernetes.io/docs/reference/kubernetes-api/)
- **元件旗標預設值**（controller 週期、grace period 等）：[https://kubernetes.io/docs/reference/command-line-tools-reference/kube-controller-manager/](https://kubernetes.io/docs/reference/command-line-tools-reference/kube-controller-manager/) ，kubelet、kube-scheduler、kube-proxy 在同層目錄。
- 以下路徑都在 `kubernetes.io/docs/` 之下。路徑偶爾會調整，失效時用站內搜尋，關鍵字用下面的章節名即可。

### 1. Rolling Update & Rollback
`Deployment controller`控制多個 ReplicaSet 。修改 `spec.template`（ex. 換 image）會建新的 ReplicaSet

##### `spec.strategy.rollingUpdate`
- `maxSurge`: 可超出 `replicas` 的 Pod 數
- `maxUnavailable`：最多不能用的 Pod 數
- 新 Pod 必須通過 readinessProbe 列入可用清單



```yaml
strategy:
  type: RollingUpdate
  rollingUpdate: {maxSurge: 1, maxUnavailable: 0}
```

##### Rolling Update（中藥）
更新時 Controller **同時擴充新的 ReplicaSet 跟縮減舊的 ReplicaSet**，透過下列約束：
- 總 pod 數上限：`replicas` + `maxSurge`
- 可用 pod 數下限：`replicas` - `maxUnavailable`
##### Rollback
把**指定的舊 ReplicaSet 的 template 複製回 Deployment**，並且取的新的 **revision** 編號
##### 常用操作

bash

```bash
kubectl set image deploy/app app=img:v2            # app 是 container name，不是 deployment name
kubectl annotate deploy/app kubernetes.io/change-cause="bump to v2"   # --record 已棄用
kubectl rollout status deploy/app                  # 阻塞到完成或失敗
kubectl rollout history deploy/app
kubectl rollout history deploy/app --revision=2    # 看該 revision 的 template
kubectl rollout undo deploy/app                    # 回上一版
kubectl rollout undo deploy/app --to-revision=2
kubectl rollout pause deploy/app                   # 暫停，可連續修改多個欄位後再 resume
kubectl rollout resume deploy/app
kubectl rollout restart deploy/app                 # 只更新 template annotation，強制滾動重建
kubectl get rs -l app=app                          # 觀察新舊 RS 的 replicas 變化
```

##### 官方文件

- Deployment（Updating / Rolling Back / Strategy / Deployment status 各小節）：`concepts/workloads/controllers/deployment/`
- ReplicaSet：`concepts/workloads/controllers/replicaset/`
- Probe 設定：`tasks/configure-pod-container/configure-liveness-readiness-startup-probes/`
- 欄位規格：`reference/kubernetes-api/workload-resources/deployment-v1/`
#### 2. Self - Healing
自我修復來自三層 reconcile loop，各自處理不同層級的故障：
[[Self-Healing]]

| 層級        | 元件                        | 行為                                                                                                                               |
| --------- | ------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| Container | kubelet                   | 依 `restartPolicy` 重啟容器；livenessProbe 失敗時 kill 並重啟；startupProbe 保護慢啟動應用                                                           |
| Pod       | ReplicaSet controller     | 實際 Pod 數少於 `replicas` 時建立新 Pod                                                                                                   |
| Node      | node-lifecycle controller | 節點失聯（NodeStatus 逾時）後標記 `NotReady` 並加上 `node.kubernetes.io/unreachable` taint，Pod 在 `tolerationSeconds`（預設 300s）後被驅逐，由 RS 在其他節點重建 |

**readinessProbe** 不重啟容器，只決定 Pod 是否列入 Service 的 Endpoints。三種 probe 的作用不同，不可混用。
##### 常用操作

bash

```bash
kubectl describe pod <pod>                      # Events、Last State、Restart Count
kubectl logs <pod> -c <ctr> --previous          # 上一次崩潰的 log
kubectl get events --sort-by=.lastTimestamp
kubectl get pod -o wide                         # 看 NODE
kubectl describe node <node>                    # Conditions、Taints
kubectl get lease -n kube-node-lease
kubectl drain <node> --ignore-daemonsets --delete-emptydir-data   # 有計畫地驅逐
kubectl cordon <node> / uncordon <node>
```

yaml

```yaml
livenessProbe:  {httpGet: {path: /healthz, port: 8080}, periodSeconds: 10, failureThreshold: 3}
readinessProbe: {httpGet: {path: /ready,   port: 8080}, periodSeconds: 5}
startupProbe:   {httpGet: {path: /healthz, port: 8080}, periodSeconds: 5, failureThreshold: 30}  # 最多等 150s
```

#### 官方文件

- Pod lifecycle（restart policy、container states、probe 三種）：`concepts/workloads/pods/pod-lifecycle/`
- Probe 設定：`tasks/configure-pod-container/configure-liveness-readiness-startup-probes/`
- Node（heartbeat、Node conditions）：`concepts/architecture/nodes/`
- Taint 驅逐（Taint-based evictions 小節）：`concepts/scheduling-eviction/taint-and-toleration/`
### 3. HPA
HPA 是 controller，每 15s（`--horizontal-pod-autoscaler-sync-period`）查詢 metrics 並調整 scale subresource 的 `replicas`。

**計算公式**：

$$\text{desiredReplicas} = \left\lceil \text{currentReplicas} \times \frac{\text{currentMetricValue}}{\text{desiredMetricValue}} \right\rceil$$

- 資源指標（CPU/Memory）由 **metrics-server** 經 `metrics.k8s.io` API 提供；自訂與外部指標需 Prometheus Adapter 或 KEDA。
- CPU 的 utilization 以 Pod `requests.cpu` 為分母，所以 **Pod 未設定 requests 時 HPA 無法運作**。
- 比值落在 tolerance（預設 0.1）內不調整。
- 縮容有 stabilization window（預設 300s）取窗口內最大 desired 值，避免抖動。可用 `behavior` 設定擴縮速率與窗口。

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
spec: 
  scaleTargetRef: {apiVersion: apps/v1, kind: Deployment, name: app}
  minReplicas: 2
  maxReplicas: 10
  metrics: 
  - type: Resource
    recource: {name: cpu, target: {type: Utilization, averageUtilization: 60}
```
VPA 調整單一 Pod 的 requests/limits，Cluster Autoscaler 調整節點數，兩者與 HPA 屬不同層級。

### 服務發現 & Load Balancer

**Service** 為一組 Pod 提供穩定的虛擬 IP（ClusterIP）與 DNS 名稱。後端由 label selector 決定，對應的 **EndpointSlice** 由 controller 自動維護，且只包含 Ready 的 Pod。

##### 服務發現
- **DNS**：CoreDNS 解析 `<svc>.<ns>.svc.cluster.local` 為 ClusterIP。Headless Service（`clusterIP: None`）則直接回傳各 Pod IP，StatefulSet 以此提供穩定的 Pod 網路身分。
- 環境變數：Pod 建立時注入既有 Service 的 `<SVC>_SERVICE_HOST` 等變數（有建立順序限制，較少使用）。
##### Load balance
- ClusterIP 不是實際綁定在網卡上的 IP。**kube-proxy** 在每個節點用 iptables（規則隨機機率選擇後端）或 IPVS（支援 rr、lc 等演算法）將流量 DNAT 到 Pod IP。這是 L4 負載平衡，以連線為單位。
- Service 類型：`ClusterIP`（叢集內）、`NodePort`（每節點開 30000–32767 埠）、`LoadBalancer`（向雲端供應商申請外部 LB）。
- **Ingress / Gateway API** 提供 L7（host/path 路由、TLS 終止），需要 Ingress Controller（如 NGINX、Traefik）實作。
- 使用 Cilium 的 eBPF kube-proxy replacement 時，不經過 iptables。

##### 5. PV / PVC 儲存編排
|物件|作用域|說明|
|---|---|---|
|PersistentVolume (PV)|叢集|實際儲存資源的抽象（NFS、EBS、CSI volume 等）|
|PersistentVolumeClaim (PVC)|Namespace|使用者對容量與存取模式的請求|
|StorageClass|叢集|定義 provisioner 與參數，供動態配置|

**綁定流程**：PVC 建立 → 靜態配置時 controller 尋找滿足 capacity / accessModes / storageClass 的 PV 並一對一綁定；動態配置時由 StorageClass 的 CSI provisioner 自動建立 PV。Pod 在 `volumes` 引用 PVC 後掛載。

**關鍵屬性**：

- `accessModes`：`ReadWriteOnce`（單節點讀寫）、`ReadOnlyMany`、`ReadWriteMany`、`ReadWriteOncePod`（單 Pod）。
- `volumeBindingMode: WaitForFirstConsumer`：延遲到 Pod 排程後才建立並綁定 volume，確保 volume 與 Pod 同可用區。
- `persistentVolumeReclaimPolicy`：`Delete` 或 `Retain`（PVC 刪除後 PV 的處置）。
- `allowVolumeExpansion: true` 時可擴充 PVC 容量。
- StatefulSet 使用 `volumeClaimTemplates`，為每個 Pod 建立獨立 PVC，Pod 重建後仍綁回同一個 PVC。

##### 6. ConfigMap & Secret
兩者都用來將設定與 image 解耦，差異在用途與處理方式：

| |ConfigMap|Secret|
|---|---|---|
|內容|非機密設定|機密資料（密碼、token、TLS 憑證）|
|儲存編碼|明文|base64（**僅為編碼，不是加密**）|
|大小上限|1 MiB|1 MiB|
|常見 type|—|`Opaque`、`kubernetes.io/tls`、`kubernetes.io/dockerconfigjson`|

**消費方式**：

1. 環境變數（`env.valueFrom.configMapKeyRef` / `secretKeyRef`，或 `envFrom`）。**Pod 啟動時讀取，之後更新不會反映**，必須重啟 Pod。
2. Volume 掛載為檔案。kubelet 週期性同步（有延遲，約 kubelet sync period + cache TTL），透過 symlink 原子替換。**使用 `subPath` 掛載的不會自動更新**。
3. 設定 `immutable: true` 可禁止修改並減少 apiserver watch 負擔。

**Secret 安全面**：預設以明文存於 etcd，需啟用 etcd encryption at rest（`EncryptionConfiguration`，或 KMS provider），並搭配 RBAC 限制 `get/list secrets`。生產環境常搭配 External Secrets Operator / Vault 等外部機密管理。

##### 7. 資源調度 Scheduling
**kube-scheduler** 對每個未綁定節點的 Pod 執行兩階段：

1. **Filter（Predicates）**：排除不符合的節點，包含資源不足、nodeSelector/affinity 不符、taint 無對應 toleration、PV 拓樸不符、port 衝突等。
2. **Score（Priorities）**：對剩餘節點評分（資源均衡、image locality、affinity 偏好、拓樸分散等），選最高分者並寫入 Pod 的 `spec.nodeName`（Bind）。

**資源模型**：

- `requests`：**排程依據**，節點 allocatable 需大於已排程 Pod requests 總和加上新 Pod。
- `limits`：**執行期上限**。CPU 超過會被 throttle（CFS quota）；記憶體超過會被 OOMKill。
- **QoS class**：Guaranteed（所有容器 requests = limits）、Burstable、BestEffort。節點記憶體壓力時，驅逐與 OOM 的優先順序為 BestEffort > Burstable > Guaranteed。

**放置控制**：

|機制|用途|
|---|---|
|`nodeSelector` / `nodeAffinity`|依節點 label 選擇節點（required / preferred）|
|`podAffinity` / `podAntiAffinity`|與特定 Pod 同處或分散|
|`topologySpreadConstraints`|依 zone / node 等拓樸域均勻分散，以 `maxSkew` 控制|
|Taints & Tolerations|節點排斥 Pod，Pod 以 toleration 容許（effect：`NoSchedule`、`PreferNoSchedule`、`NoExecute`）|
|`priorityClassName`|資源不足時，高優先級 Pod 可**搶佔**（preempt）低優先級 Pod|

**命名空間層級控制**：`ResourceQuota` 限制 namespace 資源總量，`LimitRange` 設定預設與最小/最大的 requests/limits。