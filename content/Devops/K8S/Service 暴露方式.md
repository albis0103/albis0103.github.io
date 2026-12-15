Kubernetes Service 對外暴露的三種方式，差異在於「入口層級」與「L4/L7」：

**1. NodePort**

- 在每個 Node 上開放一個固定 port（預設範圍 30000–32767），流量經 `<NodeIP>:<NodePort>` → kube-proxy → Service ClusterIP → Pod。
- L4（TCP/UDP），無 TLS 終止、無路由規則。
- 缺點：**port 範圍受限、難記**、需自行處理 Node IP 變動與前置 LB，不適合生產環境對外入口。

**2. LoadBalancer**

- 底層是 NodePort：LoadBalancer 是 NodePort 的封裝。Service 建立時，由 cloud-controller-manager 向雲端供應商（GCP、AWS、Azure）佈建外部 L4 負載平衡器，並指向各 Node 的 NodePort。
	- 建立`type: LoadBalancer` Service時，API server會同時配置 NodePort 與 `Cluster IP`
		- `spec.allocateLoadBalancerNodePorts: true`，
	- 外部 **LoadBalancer** 將流量轉送到各 Node 的 **NodePort** ，由 `kube-proxy` 轉到 pod
- 每個 Service 獨占一個外部 IP / LB，成本隨 Service 數量線性增加。
- 僅 L4，不理解 HTTP host/path。
- 地端環境需 MetalLB 等實作才有作用。

**3. Ingress**

- L7（HTTP/HTTPS）資源，只是一份路由規則（host、path → Service），本身不處理流量，必須有 **Ingress Controller**（NGINX、Traefik、GKE Ingress 等）實際執行。
- 支援 host/path-based routing、TLS 終止、rewrite、virtual hosting。
- 後端 Service 型別通常為 ClusterIP（GKE 原生 Ingress 則需 NodePort 或 container-native NEG）。
- Controller 本身需要透過一個 LoadBalancer 或 NodePort Service 暴露，因此多個 Service 可共用單一外部 IP。
	- Ingress Controller 以 Pod 運行的 L7 reverse proxy (ex. Nginx)
	- `type: LoadBalancer Service`
	- `type: NodePort`
	- `hostNetwork: true`

**比較**

| |NodePort|LoadBalancer|Ingress|
|---|---|---|---|
|OSI 層級|L4|L4|L7|
|外部 IP|Node IP|每 Service 一個|共用一個|
|TLS / 路徑路由|無|無|有|
|依賴|無|Cloud provider|Ingress Controller|
|適用|測試、除錯|單一 TCP/UDP 服務|多個 HTTP 服務|

補充：`ClusterIP` 是預設型別，僅叢集內部可達，不屬於對外暴露；Gateway API 是 Ingress 的後繼規格，提供更細的角色分離與更多協定支援。

若這是為你的 Cloud Run / GKE 作業準備，我可以再對應到 GCP 上的具體實作（GKE Ingress、NEG、Cloud Load Balancing）。

#### Exapmle
##### Backend `Deployment`
- `readinessProbe`必須設定否則 LB / Ingress 的 health check 與 endpoint 判定不可靠
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
	name: web
spec: 
	replicas: 2
	selector: 
		matchLabels: {app: web}
	template:
		metadata: 
			labels: {app: web}
		spec:
		containers:
		- name: web
		  image: nginx:1.27
		  ports:
		  - containerPort: 80
		  readinessProbe:
			  httpGet: {path: /,port: 80}
```

##### Case: Node port
```yaml
apiVersion: v1
kind: Servcie
metadata:
	name: web-nodeport
spec:
	type: NodePort
	selector: {app: web}
	ports:
	- port: 80 # clusterIP port
	  targetPort: 80 # pod port
	  nodePort: 30080
```
then
```bash
kubectl get nodes -o wide
curl http://<NodeIP>: 30080
```

##### Case: LoadBalancer
```yaml
apiVersion: v1
kind: Service
metadata:
	name: web-lb
spec:
	type: LoadBalencer
	selector: {app: web}
	externalTrafficPolicy: Local
	# 保留 client IP, 避免跨 node 第二跳
	ports:
	- port: 80
	  targetPort: 80
```
then
```bash
kubectl get svc web-lb -w
# 等待 External-IP 從 <pending> 變成真實 IP
```
- 雲端： Cloud - Controller - Maneger 自動不見
- 地端：External ip 一直是 `<pending>` ，要安裝 MetalLB 設定`IPAddressPool` + `L2Advertisement`

