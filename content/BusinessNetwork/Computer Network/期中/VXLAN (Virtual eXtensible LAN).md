### VXLAN
一種網路虛擬化技術，在解決大型資料中心中傳統 VLAN 數量受限與跨 L3 延伸 L2 的需求
#### 解決傳統 VLAN 問題

|           | VLAN                   | VXLAN                               |
| --------- | ---------------------- | ----------------------------------- |
| ID bits 數 | 12-bits(VLAN ID)       | 24-bits (VNI)                       |
| Network 數 | $2^{12}$               | $2^{24}$                            |
| 機制        | L2 broadcast 與 STP     | MAC - in - UDP<br>(L3 IP 網路上疊加)     |
| 跨區域       | 受限 L2 broadcast domain | 跨越 L3 Router 與<br>底層 IP 網路(Underly) |
#### MAC-in-UDP
VXLAN 將 VM 或 container 發出的 L2 Ethernet Frame 封裝近 UDP 

```
+-------------------------------------------------------------------------+
| Outer IP Header | Outer UDP Header | VXLAN Header | Inner Ethernet Frame|
+-------------------------------------------------------------------------+
```

- **Outer IP Header**：來源與目的地 VTEP 的 IP 位址。
	- VXLAN Tunnel Endpoint：實作 VXLAN關鍵元件，在 L2 與 L3 之間進行封裝與解封
- **Outer UDP Header**：目的連接埠預設為 **4789**。
- **VXLAN Header**：包含 24-bit 的 **VNI**，用於標示所屬的虛擬網路。
- **Inner Ethernet Frame**：原始 VM 發出的 L2 封包。

#### Control Plane
- Multicast：透過 IP Multicast 傳送 ARP請求與Unknown Unicast 封包，學習 MAC address
- BGP EVPN (Ethernet VPN)
	- 傳統 [[Switch 運作]] 對 Unknown `Destination MAC`會 Flooding，EVPN 只需要根據先前建立的 VTEP 清單，給各個 VTEP (VTEP2, VTEP3, ...)