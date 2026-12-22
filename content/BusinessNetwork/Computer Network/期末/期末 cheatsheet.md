### Switch 運作
[[Switch 運作]]
1. Learning: 檢查 source `MAC`, `PORT`，不存在新增，不一致覆寫
2. 用 `Destination MAC/Port` 查表
3. 與 Source 相同 Filtering，不同並存在 Forwarding，不同且未知 Flooding

### Router 運作
![[Pasted image 20261222085438.png]]
[[TCP IP]]
1. Find all match table：找到所有符合 Destination network IP 的 row $$\text{Dest.IP AND mask} = \text{row.IP AND mask}$$
2. Find Best: longest prefix matching row, lower metrics
3. 依查詢結果轉送對應`interface`
##### Routing Table 欄位

| IP and Mask | Next Hop | Matric | Interface |
| ----------- | -------- | ------ | --------- |
透過 Dynamic Routing Protocol (內部用 OSPF, 外部用 eBGP)與其他 Router 不斷交換路由資訊維護 Routing Table
##### 為何需要 ARP
Routing table 只有 IP 沒有 mac，轉送需要知道其 `interface`對應 `MAC`


### 無線網路

#### Propagation Problem
[[Wireless Network]]
- EMI：同頻干擾，相同頻率設備會互相干擾
- Shadow zone：無線訊號因無法穿過障礙物造成死角，越高頻越嚴重
- Multi-path inference：每個訊號經過不同延遲跟相位抵達接收端，可能會碰撞干擾
- Inverse Square law：訊號的強度與傳輸的距離成反比$$S_1=S_2\;\cdot\;(\frac{r_1}{r_2})^2$$
- Absorptive Attenuation：電磁波因為傳輸媒介，一部份能量會被轉成熱$$P(r)=P_0 \;\cdot\;e^{-r}$$
#### CSMA/CA 與 RTS / CTS
![[Pasted image 20261210203218.png]]
- 送前先聽
	- idle: 等 DIFS 還是 idle 則傳送
	- busy: 等 random time, DIFS 還是 idles 傳送
- Hidden / Expose  Terminal Problem
	- B 站台收到 A RTS 會廣播 CTS, C 就不會傳送![[Pasted image 20261210204124.png]]
	- C 站台收到 B RTS，繼續跟 D 通信![[Pasted image 20261210204213.png]]


### WAN

|      | Leased Line                     | Carrier Ethernet      | MPLS |
| ---- | ------------------------------- | --------------------- | ---- |
| 層級   | Layer 1                         | Layer 2               |      |
| 業者提供 | 一條固定速率的電路                       | Ethernet Port 介面      |      |
| 誰管理  | 客戶，自行**設定 Frame 格式**（PPP, HDLC） | 電信商，使用者**直接用現成 Port** |      |
| 範例   | T1, T3                          | E-LAN                 |      |

#### MPLS (Multi Protocol Label Switching)
每個封包都要用 router 做 LPM 查表，成本高
1. Ingress router 決定最佳路徑指派 label （layer 2.5）
2. 中間 router 只根據 label 查表轉送固定路線
3. 整條路線稱 LSP ( label - switched path)
##### 例子
大型企業內關鍵應用（CRM, VoIP）要求高可靠性與安全性

#### Last mile
Carrier 提供的基地台到用戶的最後一段路徑，因為成本、部署難度被認為最具挑戰性的部分
- 有線：FTTH
	- 將光纖延伸到加基礎建設成本昂貴、安裝複雜
- 無線：5G
	- 高頻段訊號覆蓋範圍有限不易穿透，需部署大量小基地台


### Client / Server 與 P2P
[[WAN and application]]

|     | Client / Server                                                      | P2P                                                            |
| --- | -------------------------------------------------------------------- | -------------------------------------------------------------- |
| 優點  | 集中管理<br>：集中單一Server容易監控與維護<br>安全性<br>：中央 Server 控制存取權限               | 去中心化<br>：節點互相平等，更靈活<br>低成本<br>：無中央 Server<br>擴展性<br>：更簡單，加入新節點 |
| 缺點  | 單點故障<br>：中央 Server 影響整體系統<br>成本<br>：中央 Server 成本較高<br>擴展性<br>：只能垂直擴充 | 安全性<br>：節點之間能互相通信<br>效能<br>：可能因節點資源影響                          |


#### Example: Skype
![[Pasted image 20261215230116.png]]
運作流程：
1. 透過 Skype Central Server 登入
2. 每個 node 資源足夠可做 supernode 存 IP Directory，client 透過 supernode 獲取用戶的 IP
3. Client 直接與用錄通信

### VPN
[[TCP IP]]
- Remote Access（`SSL`）：允許個人用戶從任何地方安全連接到工作網路
- Site-to-Site （`IPsec`）：站點與站點間連接兩個或多個網路
#### IPsec

|     | Transport mode                                        | Tunnel Mode                                                |
| --- | ----------------------------------------------------- | ---------------------------------------------------------- |
| 封包  | 只加密封包 payload<br>![[Pasted image 20261215011115.png]] | 加密整個封包外面加上 `NewIP`<br>![[Pasted image 20261215011136.png]] |
| 適用  | Host to Host                                          | Gateway 之間                                                 |
| 安全  | 較好，提供了 Host-to-Host 的保護                               | 較差，Host 到 Gateway 沒保護                                      |
| 成本  | 較高，每台主機都要設定 IPsec                                     | 較低，只需設定 Gateway                                            |

### 兩個小組報告心得
#### 雲原生與 Kubernetes

主要內容
- 介紹雲原生與 Kubernetes 7 大特性（Self Healing, Rolling Update, Auto scaling...）
- 實作浮水印平台並讓 worker 動態擴縮容
與課程關係
- Container 層的 Self Healing 重啟失敗時採用 Exponential Backoff，跟 Ethernet CSMA/CD 的 Exponential Random Backoff 是同個思路，用隨機必讓避免同時一直重試持續失敗
- k8s pod 之間通訊是透過 coreDNS 解析服務名稱，用 Cluster IP DNAT 進行通信，不是直接 IP 通信
心得
- 更深入理解 K8S 完整架構，其 Control Plan 與 Node 的關係[[Control Plan and Nodes]]
![[Pasted image 20261218171527.png]]


### 網路監控軟體應用
- 透過 GCP 建構網路監控環境，Zabbix 監控 Server 狀態，ntopng 監控 Ingres 流量
與課程關係
讓我更了解 flow control 與 congestion control 差異，兩者雖然都是做流量的管理，但是flow control 針對的是接收端 Server 的 Buffer size，Congestion Control 是所有 node 一起針對整體網路環境流量做控制
心得：
[[SNMP (Simple Network Management Protocol)]]
- 更深入理解 SNMP agent 透過 OID 去管理
![[Pasted image 20261019095613.png|420]]

#### 網站類型
- static website: 事先寫好的固定 HTML 
- dynamic website：server 端接收到請求才產生HTML 傳送
- active website：Server 傳 JavaScript / applet，由 Client Browser 執行