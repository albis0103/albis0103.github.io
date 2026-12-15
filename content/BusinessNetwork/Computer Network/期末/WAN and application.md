#### WAN
- 由電信商（carrier）提供，企業向其租用
- 計費依賴頻寬與 SLA


|      | Leased Line 租用專線 | PSDN <br>(Packet Switch Data Network) | Carrier Ethernet          | MPLS                        |
| ---- | ---------------- | ------------------------------------- | ------------------------- | --------------------------- |
| 業者提供 | Layer 1，一跳專用電路   | Layer 2，Virtual Circuit 的 Frame 轉送    | Layer 2，Ethernet Frame 轉送 | Layer 3，依 Header 內 Label 轉送 |
| 誰管理  | 客戶自行             | 業者                                    | 業者                        | 業者                          |
| ex.  | T1, T3           | ATM                                   | E-LAN                     |                             |

#### Last mile
電信業者的接入節點到用戶端設備的接取段（access network）
- 常見：DSL, cable modem, 光線（FTTH）

#### SD-WAN
用撋體集中管理多條 WAN 線路（MPLS, 寬頻, LTE），依應用動態選最佳路徑


### QUIC (Quick UDP Internet Connection)
- 建立在 UDP 上，HTTP / 3 使用，內建 TLS1.3，連線跟加密握手縮短到 1-RTT
- 用 connection ID 辨識連線，不是 ID, Port
- Multi Stream 避開 TCP 的 head - of - line blocking（HTTP / 2 就有，但因為 TCP ，Multi stream 會 blocking）
