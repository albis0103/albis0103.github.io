
**定義**

ATM 是以固定長度 cell（信元）為傳輸單位的面向連線（connection-oriented）交換技術，為統計多工，原本是 B-ISDN 的核心。它想用同一套網路同時承載語音、視訊與資料。

**Cell 結構**

- 固定 53 bytes：5 bytes header + 48 bytes payload。
- 固定長度讓硬體交換容易實作，延遲與抖動（jitter）也可預測。
- Header 的主要欄位：
    - GFC（僅 UNI 有，4 bits）。
    - **VPI/VCI：識別虛擬路徑與虛擬通道**（UNI 為 8 + 16 bits，NNI 為 12 + 16 bits）。
    - PT：payload 類型。
    - CLP：cell 遺失優先權（1 bit），擁塞時優先丟棄 CLP=1 的 cell。
    - HEC：header 的 CRC-8，可做單位元錯誤修正與 cell 邊界同步。

**運作機制**

- 通訊前先建立虛擬電路（PVC 為手動設定，SVC 為信令動態建立）。
- 交換器依 VPI/VCI 查表轉送，並在每一跳改寫這兩個值，所以是標籤交換（label swapping），而不是依位址路由。
- 「非同步」的意思是 cell 不綁定固定時槽（對比 TDM 的同步時槽），有資料才佔用頻寬，屬統計多工。scheduler RR 方式輪詢所有連線。


**服務類別（QoS）**
switch 依 QoS VPI / VCI 判斷屬於哪種 QoS
- CBR（固定位元率）
- rt-VBR（即時可變位元率）
- nrt-VBR（非即時可變位元率）
- ABR（可用位元率，有流量回饋）
- UBR（未指定位元率，盡力而為）

流量管理機制包括 CAC（連線許可控制）、UPC/策略（policing，常用 GCRA/漏桶演算法）與 traffic shaping。

**優缺點**

- 優點：可預測的低延遲與抖動、有 QoS 保證、硬體交換快。
- 缺點：
    - 48-byte payload 加 5-byte header，額外負擔約 9.4%；加上 AAL5 padding 與 trailer，對 IP 封包的實際負擔更高，業界稱「cell tax」。
    - 信令與管理複雜。
    - 與 IP 的對應不自然。

**現況**

ATM 曾是電信骨幹與企業 WAN 的主流，也是 ADSL 的底層（PPPoA、PPPoE over ATM）。之後被 IP/MPLS 與 Ethernet 取代。MPLS 沿用了其標籤交換概念。現在 ATM 只剩部分舊式 DSL 與電信遺留系統。

