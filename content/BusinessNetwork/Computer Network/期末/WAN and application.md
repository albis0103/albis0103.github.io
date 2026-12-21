#### WAN
- 由電信商（carrier）提供，企業向其租用
- 計費依賴頻寬與 SLA



|            | Leased Line               | Carrier Ethernet                | MPLS                                   |
| ---------- | ------------------------- | ------------------------------- | -------------------------------------- |
| Layer      | Layer-1 Phisical          | Layer-2 Datalink                | Layer 2.5 datalink 與 network 之間        |
| Carrier 提供 | 提供一條專用固定速率的電路             | 提供 Ethernet 服務<br>Router 視為 LAN | 在共用線亂上提供一個 IP 網路<br>Router 視為 next hop |
| User 使用    | 要自己做 Fram 設定等 (HDLC, PPP) | 可以直接使用現成 Port，只需要做 Ethernet 管理  | 直接使用 IP 網路，Carrier 負責所有 label 管理       |
| 成本         | 高                         | 低                               | 最高                                     |
| 範例         | T1, T3                    | E-LAN                           | Label Switch Path                      |

#### PSDN (Packet Switched Data Netwrok)
由 Carrier 建立營運的共享式封包交換網路 ，User 不用管 switch, trunk line 怎麼運作

#### MPLS (Multi-Protocol Label Switching)
Layer 2.5，透過 Traffic Engineer (Label Switch path) 決定Forward 路徑，Router 不用查表選 LPM

#### WAN Optimization
WAN的頻寬成本高，透過在流量大的共用線路兩端裝 WAN optimization 設備
- 壓縮 Compression：傳送端把資料壓小，接收端還原
- 快取 Caching：兩端各存一份傳過的資料

#### Cellular Network
- 為何用多個 cell 不用單一中央收發器：為了 **channel reuse**
- 距離越遠訊號越弱、速度越低
- 移動中 throughout 下降，要 handoff
- Macro cell ：大功率塔台，涵蓋範圍大但室內品質差（穿過建築物書哀剪）
- small / femto cell：低功率小型基地台，裝在室內或人潮密集處補強

#### Last mile
電信業者的接入節點到用戶端設備的接取段（access network）
- 常見：DSL, cable modem, 光線（FTTH）, ADSL

#### SD-WAN
用撋體集中管理多條 WAN 線路（MPLS, 寬頻, LTE），依應用動態選最佳路徑


### Application
### QUIC (Quick UDP Internet Connection)
- 建立在 UDP 上，HTTP / 3 使用，內建 TLS1.3，連線跟加密握手縮短到 1-RTT
- 用 connection ID 辨識連線，不是 ID, Port
- Multi Stream 避開 TCP 的 head - of - line blocking（HTTP / 2 就有，但因為 TCP ，Multi stream 會 blocking）

#### Skype
- Login server：Skype Central Server
- host node、super node：任何 host 可成為 super node，super node 負責儲存其他用戶 IP
![[Pasted image 20261215230116.png]]
運作流程：
1. 透過 Skype Central Server 登入
2. 每個 node 資源足夠可做 supernode 存 IP Directory，client 透過 supernode 獲取用戶的 IP
3. Client 直接與用錄通信

#### E-mail
- 寄信：用 SMTP `TCP:25`
- 收信（client）：
	- IMAP `TCP:143`（存在 mail server），POP3 `TCP 110` 存在本地端

#### Web 2.0
用 `HTTP1.1` + `AJAX` 處理動態網頁內容，不用向 Server 請求整個網頁重載，請求 Javascript 依附在 HTML 上