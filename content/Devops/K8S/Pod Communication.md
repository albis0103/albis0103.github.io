#### K8S Network requirement
- Pod 自己看到的 IP 跟外面看到的 IP 要一致且唯一
- Pods 之間不依賴 NAT (Network Address Translation)進行溝通
- 所有 Nodes可以向 Pods 溝通

####  Pod 內 Containers
- 共用同個 Network Namespace, 透過 `localhost:<port>`通信
- 可用 IPC （共用 `shareProcessNamespace`、共享 volume, SvsV IPC）

#### Node 內 Pods（傳統 CNI 作法）
- Pod 的 `veth pair` 一端在 Pod `netns` (network namespace)，另一端在 Node 上 Bridge (ex. `cni0`, `root netns`)2 的 ARP Table![[Pasted image 20261107145904.png]]

#### Pods Communication 跨 Node（CNI + Plugin）

1. Pod1 經過 `veth pair` 送到 Node A 的 root netns
2. Bridge (ex. `cbr0`)判斷目的地
3. Bridge 發現 IP 不在他的 `ARP Table`，送封包到 `eth0` (default route)
4. Network layer 依據 **Node的 CIDR block** 把封包送到 Node B
5. Node B ARP 查詢，轉送到 `veth`(Pod4)
![[Pasted image 20261107150927.png]]
##### CNI Plugin
- **Overlay** (VXLAN / IPIP )：設定最簡單，**封裝後經 Node網路轉送** [[VXLAN (Virtual eXtensible LAN)]]
	- ex. Flannel VXLAN, Calico IPIP
- **Underlay**（BGP）：Node 間以 BGP **交換 Pod CIDR（廣播 pod 網段），無封裝**
	- ex. Calico BGP
- eBPF：在網卡驅動層（XDP / TC hook）攔截封包，不用切換 Kernel Space 就能查 `iptable`

#### 透過 Service Communication
Pod IP 會因為重建改變，通常用 Service 
- 流程：Pod A 查 DNS → 得到 ClusterIP → 封包在 Pod A 所在節點被 DNAT 為某後端 Pod IP → 經 CNI 送達 Pod B。
- **Cluster IP**
	- 虛擬IP，由 kube-proxy (`iptables`/ `IPVS`) 或 Cillium eBPF 做 DNAT 轉送給後端 Pod 跟 負載均衡
- **Headless Service**（`clusterIP: None`）
	- DNS 回傳 Pod IP
	- 適用 StatefulSet 等，虛擲連特定 Pod
- 服務發現：`CoreDNS`解析`<svc>.<namespace>.svc.cluster.local`

#### Access Control
- 預設全通；用 **NetworkPolicy**（需 CNI 支援）以 label selector 限制 ingress/egress。
- 需要 mTLS 與 L7 控制時，可加 Service Mesh（Istio、Linkerd），以 sidecar 或 ambient 模式攔截流量。mn