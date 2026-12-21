最重要的是 router 三步驟（每年必考），其次是 mask 計算、ARP、IPv4 與 IPv6 的差異。

### 分層與協定比較

- Layer 1–2 用 OSI 標準；Layer 3–4 標準主要來自 IETF，稱 TCP/IP 標準，文件是 RFC。
- 核心標準是 IP、TCP、UDP。Layer 3 還有 ICMP 和 ARP。

|     |     |                     |            |             |
| --- | --- | ------------------- | ---------- | ----------- |
| 協定  | 層   | 連線                  | 可靠性        | 重量          |
| TCP | 4   | Connection-oriented | Reliable   | Heavyweight |
| UDP | 4   | Connectionless      | Unreliable | Lightweight |
| IP  | 3   | Connectionless      | Unreliable | Lightweight |

### 階層式 IPv4 位址與 mask

- IPv4 共 32 bits，分 network、subnet、host 三部分，各部分長度不固定。Network 部分由 IANA 等機構分給組織。
- 切割 Subnet：為了方便管理，避免 broadcast 封包給整個網路
	- CIDR (Classless InterDomain Routing): 將多個網段**合併**，減少 Routing Table（左移：$4*$`/24` $=$`/22`）
	- VLSM(Variance Length Subnet Mask)：將網路**切割**成不同長度 Subnet
- mask: 用來計算 Network Address（`addr` AND `mask` = network / subnet address），裡面的 `1` 對應 Network ID 跟 Subnet ID

|                 | 作用                                    | 設錯的影響                    |
| --------------- | ------------------------------------- | ------------------------ |
| Subnet Mask     | 判斷是否在同個網段                             | 無法判斷**是否要將流量交給 Gateway** |
| Default Gateway | 目的地不屬於本網段，Router 會轉送到 Default Gateway | 無法向外其他網段連線               |
### Router 運作（中藥）
![[Pasted image 20261220111623.png]]
1. **Find All Matched Row**：找到 Routing Table 中所有符合`Dest Net IP` 的 Row$$\text{Dest-ip}\;\cdot\;\text{Dest-mask}=\text{row-ip}\;\cdot\;\text{row-mask}$$
2. **Find Best Matching**：選 Longest Prefix Matching，若長度相同則比較 metrics（ex. cost）
3. **Forwarding**：從該列 `Interface` 送出，交給 Next-hop Router (透過 gateway)

| Destination IP / mask | Next hop      | Metrics | Interface |
| --------------------- | ------------- | ------- | --------- |
| `192.168.10.0/24`     | `192.168.1.2` | `10`    | `eth1`    |
| `172.16.0.0/20`       | `192.168.1.3` | `20`    | `eth2`    |
| .....                 |               |         |           |
##### note
- Switch Table 每列是 MAC, Routing Table 每列是 IP range
- Default route `0.0.0.0/0`一定 match ，但長度最短
- 常用 row 會被存進 Route Cache 加速，但路由會變，要很快刪除

#### ARP Address Resolution Protocol
- Router 知道 **`Next-Hop` IP** 但不知道 **`Next-Hop` MAC**，ARP 透過 IP address 詢問目標實體 MAC address
- 每 Hop MAC 都改寫，IP 不變
1. 廣播 `ARP Request` : "10.11.0.87"你的 MAC（`EUI-64`）?
2. 其他裝置不回， 10.11.0.87  reply (unicast)  `ARP Response`
3. 存入 ARP Cache

#### ARP Poisoning
攻擊者發偽造的 ARP Reply，將 IP 對應到自己的 MAC 竊聽資訊

#### Dynamic Routing
1. 透過 Hello 封包建立鄰居關係，並計算 metrics
2. 彼此交換廣播 linkstate 封包
3. 計算最短路徑更新 routing table（Dijkstra, Bellmenford）
Routing 是規劃封包從 Source 到 Destination 的過程，Forwarding 是決定傳送到下一點的過程
### IPv4 與 IPv6

- **IPv4 header**：Version 值是 4；Header Length 與 Total Length 標示封包大小；Identification、Flags、Fragment Offset 用於 fragmentation。
    - **TTL**：寄送端設定（通常 128），每經一個 router 減 1，減到 0 就丟棄，可能回 ICMP 錯誤訊息。
    - **Protocol**：說明 `payload` 是什麼 Transport Layer Protocol 的資料 ，1=ICMP、6=TCP、17=UDP。
    - **Header Checksum**：只檢查 header 錯誤，錯誤就丟棄，沒有重傳，所以 Internet 層仍不可靠。
    - Options 很少見，可能代表惡意封包。
- IPv4 32 bits 有 40 多億個位址，但 IANA 以大塊分配，只有14% 在使用却已無法分配給新組織。IPv6 是 128 bits，但流量仍少。

- **IPv6 的差異**：
    - **沒有 fragmentation**：封包大到網路承受不了就丟棄，寄送端先用 MTU 探測路徑上的最大封包。
    - **沒有 Header Checksum**：交給傳輸層處理錯誤，減少每個 router 的處理時間。
    - **TTL 改名為 Hop Limit**（不是移除）。
- **IPv6 位址書寫規則**：每段開頭的 0 可省略；連續全 0 的段可縮成 ::，每個位址只能縮一次。有多組全 0 時縮最長的一組，長度平手時縮第一組


### TCP 與 UDP
#### TCP 
- Message 切成 Segment，放進 IP 封包
- 每個 Segment 有序號(Sequence number)，接收端依序號重組
- 正確回 Ack，錯誤依錯誤 seq 重傳
-  Header: 20 bytes, Flags: SYN, FIN, ACK, URG, PSH, RST
##### TCP Reliable Communication
**三向交握（建立）**
1. A → B：SYN
2. B → A：SYN/ACK
3. A → B：ACK

**四步關閉（正常）**
1. FIN →
2. ← ACK
3. ← FIN（對方可先傳完 Data）
4. ACK →

**強制中斷** (abrupt close)
- RST，立即關閉，對方不回確認

##### 爲何不每一層都 Reliable
#### UDP
- 不分段、無序號、無 Ack，整個訊息放進單一 Datagram
- Header 8 bytes


- Port 識別 Host 上 Application

**何時用 UDP**

- 訊息短（DNS、SNMP）
- 延遲比遺失更糟（語音、視訊）


### NAT (Network Address Translation)
- NAT 把內部 private IP 與 port 轉換成對外的 public IP 與 port，用於節審 public IP
- 外部看不到內部位置，對內外主機都透明（Transparent）
- Private IP
	- Class A: `10.0.0.0/8`
	- Class B: `172.16.0.0/12`
	- Class C: `192.168.0.0/16`
- 透明性 Transparent：Client 與 Server 主機 IP 都不用改，也不用知道 NAT 存在
- NAT 一個 IP 可以有 4000 多個 Ephemeral Port（臨時 port）
#### NAT Traversal
讓兩個不同內網的設備能直接連線，滿足特殊服務需求（ex. IPsec, VoIP）
- STUN (Session Traversal Unit NAT)
	- 設備跟 STUN Server 請求公網 IP 跟 Port，直接用此通訊
	- 無法穿透 Symmetric NAT（向外Destination 不同，NAT 分配不同 IP）
- TURN (Traversal Using Relay around NAT) STUN 失敗手段
	- TURN Server 作為 雙方 Relay 產生專屬的 Relayed Transmission address（relay port）給雙方通訊
### DNS Domain Name System
UTP 53, 是 Internet 階層命名系統，把 Domain Name 解析成 IP 。
- Domain is group of resource **under the control of organization.**
- hosts 檔（`/etc/hosts`）是本機對照表，OS 先看 hosts找不到查DNS
##### Domain Name Tree
- 頂層 domain （TLD or First Layer Domain）由 ICANN or registry 管理 
- 13 組 root DNS Server，命名 A~Z (`a.root~server.net`~ `m.root~server.net`)

| 階層               | 說明                                                                |
| ---------------- | ----------------------------------------------------------------- |
| Root             | 所有 domain；總共有13 組 root server（補充：以 anycast 部署大量實體節點）              |
| Top-level domain | Generic（.com、.edu、.gov）或 country（.au、.ie、.ch）；2012 年起可申請管理新的 gTLD |
| Second-level     | 組織名稱（microsoft.com），競爭激烈                                          |
| Subdomain        | 組織內再細分                                                            |
| Host             | 最底層的個別主機                                                          |

![[Pasted image 20261213163053.png]]
##### Recursion Query: 查詢 `dakine.pukanui.com`
實際查詢沒有 Cache 時，會依序查 root → TLD → authoritative。
1. Host (client) 跟本地 DNS Server 送 `DNS Request`，本地 DNS Server 沒有資料，全權負責向外找
2. 本地 DNS Server 問 `.com` 的 Authoritative  DNS Server ，回覆 `pukanui.com` DNS Server IP
3. 本地 DNS Server 問 `pukanui.com` 的 Authoritative  DNS Server ，回覆 `dakine.pukanui.com` DNS Server IP
4.  本地 DNS Server 問 `dakine.pukanui.com` 的 Authoritative  DNS Server ，再由本地 DNS Server 把回覆交給 Host(Client)

##### DNS Open Resolver
Open Resolver 是一台接受任意 IP 遞迴查詢 (`rd=1`) 的 DNS Server，沒用 ACL 限制來源。
##### DNS Open Resolver 弱點
對外部任意來源開放 DNS Recursive Query
##### 威脅： DNS Reflection DDoS
- 攻擊者把來源 IP 偽造成受害者，像 Open Resolver 送請求，且選擇回應很大的紀錄類型（`ANY, DNSKEY, TXT`）
- 大型回應會被反射到受害者，受害者看到流量來自大量的合法 Resolver 難用單一來源封鎖

##### DNS Resource Record
- `A` **(Forward lookup)**: Domain name $\rightarrow$ IP
- `AAAA` **(Forward lookup)**: Domain name $\rightarrow$ IP
- `PTR` **(Reverse lookup)**: IP $\rightarrow$ Domain name
- `SOA`: Server 、管理者資訊
- `CNAME`：網域別名
##### Forward Lookup
：Domain → IP(`A`, `AAAA`)。本機先查 Cache，問 Local DNS。沒答案再向 root, TLD, authoritative 逐層查，回傳 IP 並 Cache
##### Reverse Lookup
：IP → Domain (`PRT`)。把查詢的 IP 轉換成 Domain

##### CDN Application（ex. Akamai）
DNS 依使用者位置回傳最近的伺服器（CDN），降低延遲

### SNMP Single Network Management Protocol
[[SNMP (Simple Network Management Protocol)]]
- 用來監控與管理 IP網路中網路設備（Router, Switch, Firewall..）
- UDP 161 (Manager $\rightarrow$ Agent `GET, SET`)
- UDP 162 (Agent $\rightarrow$ `Trap`)
- Agent 透過 MIB Database 管理裝置，每個物件有唯一 `oid` 
- v1/v2 認證薄弱（community string 明碼）；v3 加入認證與加密。



### VPN
透過在 Internet 建立安全通道來通信的虛擬網路技術
- site-to-site VPN: `IPsec`
- Remote access VPN: `SSL/TLS`
- `IPsec`能保護 Host to Host，所有上層協定

|       | IPsec                                | SSL/TLS                                          |
| ----- | ------------------------------------ | ------------------------------------------------ |
| layer | Layer 3<br>(Internet)                | Layer 4以上<br>（Between Transport and Application） |
| 保護範圍  | 保護所有上層流量<br>（Transport, Application） | 只保護該協定應用<br>ex. HTTPS                            |
| 設定    | 需安裝設定 gateway，較複雜                    | 免安裝，較簡單                                          |
##### IPsec 兩種模式

| Transport Mode                       | Tunnel Mode                          |
| ------------------------------------ | ------------------------------------ |
| 只加密 payload，用於 host to host          | 加密整個封包加 `NewIP` Header，用於 gateway 間  |
| ![[Pasted image 20261215011115.png]] | ![[Pasted image 20261215011136.png]] |

### ICMP, ping, traceroute
是 IP 協定，但是是 IP 的 Payload，有獨立的 Head Structure

| IP Header | ICMP Header / data | Payload |
| --------- | ------------------ | ------- |

- ICMP (Layer 3, IP port 1): 兩類訊息，Error Report 跟 Query
	- 錯誤回報 Error Report: `Destination Unreachable`...
	- 診斷與查詢 Query: `echo request / response
- `traceroute`：在路徑上依序送 `TTL = 1,2,3,..,` 的封包，從每個封包 `TTL` 歸零時回 `ICMP Time Exceed` 來獲取路徑上每一跳
### 路由協定
- Border Router：位於網路邊界，一邊網路外部一邊 AS 內
- Internal Router：位於 AS 內，連接連接網路中不同 Subnet

| Protocol | 用於                                 |
| -------- | ---------------------------------- |
| OSPF     | AS 內部，用 link - state (dijkstra) 路由 |
| EIGRP    | AS 內部，Cisco 專屬                     |
| BGP      | 外部，ISP 與組織間或 AS 之間                 |
