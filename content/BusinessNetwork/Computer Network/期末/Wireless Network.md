### Wireless Network - 1
#### 基本架構
- 802.3與802.11 皆運作於 Layer 1 與 Layer 2
- 802.11 目前主流 WLAN 技術，**Wi-Fi Alliance** （802.11設備製造商產業協會） 對眾多 802.11 標準作互通測試（interoperrability testing），通過才能用 Wi-Fi 標誌，也會自行發展標準 WPA, WPA
 - Wireless Access Point (AP) 連接 Client 與有線 Ethernet，讓用戶端能存取有限 LAN 上的伺服器連往 Internet 的 router

#### 無線電訊號傳播（Radio Signal Propagation）
##### 頻率與天線
- 光纖用波長（wavelength）衡量，無線電用頻率衡量
- 資料 LAN 典型頻率 500 MHz - 10 GHz
- 全向天線（Omnidirectional）：訊號向四面八方擴散，衰減快。手機使用權向天線，不用對準基地台
- 碟型天線（Dish antenna）：訊號集中在窄範圍，可傳較遠，**有方向性**必須對準接收端
	- 手機位置跟方向都在變，需要用 Omnidirectional antenna

#### Wireless Propagation Problem（中藥）
[[Wireless Propagation Problem]]
- **EMI (Electromagnetic Inference)**：同頻干擾（co-channel），遇到相同頻率的裝置會互相干擾
- **Inverse Square Law**：訊號強度與距離成反比（$\frac{1}{r^2}$），距離越遠訊號越弱$$S_2=S_1 \cdot (\frac{r_1}{r_2})^2$$
- **Absorptive Attenuation**：電磁波穿過介質時（水、空氣），能量會被轉成熱而衰減$$P(r)=P_0\cdot e^{-r}$$
- **Shadow Zone**：傳輸訊號因沒辦法穿過障礙物造成死角，頻率越高越嚴重
- **Multipath interference**：訊號因反射、閃射、繞射等，會經過不同的延遲跟相位抵達接收端，造成疊加干擾

#### 無線電頻段與頻寬
[[頻段與頻寬]]
- **Frequency Spectrum**: 指定範圍內($0\rightarrow \infty$ 所有頻率)不同頻率強度變化
- **Service band**: 頻率被切成的區塊，各專用於特定服務
- **Channel**: Service band 再分成多個 Channel，一個訊號只在單一 Channel 傳送，互不干擾
- **Channel band**: Channel 最高頻率 - Channel 最低頻率

##### 頻寬與速度：Shannon
傳輸速度與 channel 頻寬成正比，理論傳輸速度：$$C=B\cdot \log_2(1+S/N)\\ S/N=10\log_{10}SNR$$[[分貝 Decibel]]
- 寬頻寬是高速關鍵，提高 $S/N$只有小幅幫助，因為在 $\log$ 很難提升
#### Broadband 與 Narrow Band
- Broadband: 寬 Channel 頻去，高速。即使不是無線電系統，高速都稱 broadband
- Narrowband: 窄Channel 頻寬，低速（傳統分界 200kbps）

#### Golden Zone 黃金頻段
- 約 $500MHz$ 到$10GHz$ 的頻率範圍，多數組織用的無線技術集中在這
- 高頻率傳播問題嚴重，低頻率可用頻寬不足

| 頻率        | 傳播特性                                               | 可用頻寬 |
| --------- | -------------------------------------------------- | ---- |
| $<500MHz$ | 穿透能力好                                              | 少    |
| $>10GHz$  | 容易被遮蔽（Shadow Zone）<br>衰弱明顯（Absorptive Attenuation） | 多    |
#### $2.4GHz$與$5GHz$

|                       | $2.4GHz$                                               | $5GHz$                              |
| --------------------- | ------------------------------------------------------ | ----------------------------------- |
| 範圍與一致性                | 各國定義相同<br>$2400-2483.5\;Mhz$<br>較便宜（免授權頻段）             | 各國使用範圍不同<br>約$5150-5185\;MHz$<br>較貴 |
| $20MHz$ 非重疊 Channel 數 | 3個（1, 6, 11）<br>                                       | 20個 以上                              |
| 傳播特性                  | 較好                                                     | 頻率高傳播距離較短<br>shadow zone 嚴重         |
| 其他                    | 附近 AP 在同一 20 MHz channel 傳送會產生 co-channel interference | 部分 AP 可同時使用兩個 channel 提供更快速度        |
複習題答案：

- 2.4 GHz 主要優勢：傳播特性好（距離較遠、穿透較佳），且全球頻段一致、設備成本低。
- 5 GHz 主要優勢：總頻寬更多，可有更多非重疊 channel，鄰近 AP 能避免 co-channel interference，並支援更寬 channel 以得到更高速度。

#### Spread Spectrum
- 2.4 $GHz$ 與 5 $GHz$ 法規要求要展頻
- 目的：減輕傳播問題（Multi-path inference），**不是** WLAN 安全
##### FHSS (Frequency Hopping Spread Spectrum)
- 將頻段切割小頻道 $(f_1,\cdots,f_7)$ ，傳送端與接收端透過 PNS 序號決定變換頻道
- PNS序號隨時間隨機亂數
- 缺點：頻寬小
- ex. `802.11`
![[Pasted image 20261210171531.png]]
##### DSSS (Direct Sequence Spread Spectrum)
將原始訊號與 PNS 訊號（Barker code）相乘，分散於寬頻段傳送，接收端有相同的 PNS，將展開的訊號還原成原本訊號
- ex. `802.11b`
##### OFDM(Orthogonal FDM)
類似FDM ，同時傳送多個具正交性的子載波訊號（Subcarrier），透過正交性資料重疊不會乾擾
- ex. `802.11a
![[Pasted image 20261210183348.png]]

#### Frame Translation（`802.11`$\rightarrow$ `802.3`）
1. Source 傳送 `802.11` Frame 給 AP
2. `802.11` Frame 格式無法在 `802.3` Ethernet 上傳送
3. AP 轉換 `802.11` header $\rightarrow$ `802.3` header
	- 丟棄屬於 `802.11` MAC 層
		- `Frame Control`, `Duration/ID`, `Sequence`...
	- 映射欄位 (`addr 1-4`$\rightarrow$ `DA/SA`)

|oDS|FromDS|Addr1|Addr2|Addr3|Addr4|802.3 DA|802.3 SA|
|---|---|---|---|---|---|---|---|
|1|0（STA→AP）|BSSID (RA)|SA (TA)|DA|—|**Addr3**|**Addr2**|
|0|1（AP→STA）|DA (RA)|BSSID (TA)|SA|—|**Addr1**|**Addr3**|
|1|1（WDS/Mesh）|RA|TA|DA|SA|**Addr3**|**Addr4**|
|0|0（IBSS/管理）|DA|SA|BSSID|—|Addr1|Addr2|

BSSID、RA 和 TA 只在無線跳（hop）內有意義，不會出現在 802.3 frame 中。

#### BSS 與 ESS
![[Pasted image 20261210193432.png]]
- **SSID (Service Set ID)**: 網路名稱，**BSSID**: AP 的 MAC
- **BSS**(Basic Service Set): Wifi 最小邏輯單位，AP涵蓋範圍
- **ESS**(Extends Service Set)：多個 BSS 透過 DS 相連
	- DS (Distribution System): 連接多個 BSS 的骨幹網路(Ethernet)，也會做 Frame Translation

#### Access Control: CSMA/CA + ACK
- MAC (Media Access Control)： 決定裝置何時可傳送，使 Channel 內同一時間只有一裝置傳送
- 802.11 MAC Frame（SuperFrame）
	- PCF(Point Coordination Function)：集中協調功能，AP控制，非競爭傳輸
	- DCF(Distribution Coordination Function)：分散協調功能，CSMA / CA 進行，競爭式傳輸![[Pasted image 20261210202329.png]]
- **CSMA/CA + ACK**
	- 是隨機存取的 MAC 協定，在傳送前要先偵測 channel ，透過 Random Backoff 降低多站台同時傳送的機率
![[Pasted image 20261210203218.png]]
- **NAV (Network Allocation Vector)** ：每個站台紀錄 MAC 封包（ex. RTS, CTS, ..）內 `Duration / ID`欄位所需時間
##### IFS (Interval Frame Space) 快到慢
- SIFS：立刻回應的封包（RTS, CTS, ACK）
- PIFS：PCF下，傳 Frame 需等待時間
- DIFS: DCF 下，傳 Frame 需等待時間
- EIFS：錯誤重傳所需時間

##### Hidden Terminal problem
Ａ、Ｃ雙方聽不到對方通信，同時跟Ｂ通信，then B collision，Ａ、Ｃ並不知道有 collision
![[Pasted image 20261210204124.png]]

##### Exposed Terminal problem
Ａ、Ｂ正在通信，Ｃ聽到信號以為Ｄ Busy，放棄傳送
![[Pasted image 20261210204213.png]]

#### RTS / CTS
1. Sender (Host A)送之前會先發 RTS (Request To Send)給 AP (AP C)
2. AP 收到 RTS 會廣播 CTS 說明目前正在通訊資訊

#### 802.11 標準
### 速度、狀態、頻段、頻寬

|                   | 速度                                       | 狀態                     | 頻段          | 頻寬                                        |
| ----------------- | ---------------------------------------- | ---------------------- | ----------- | ----------------------------------------- |
| 標準                | 額定速度                                     | 市場狀態                   | 頻段          | Channel 頻寬                                |
| 802.11a           | 54 Mbps                                  | 過時但仍在使用                | 5 GHz       | 20 MHz                                    |
| 802.11g           | 54 Mbps                                  | 過時但仍在使用                | 2.4 GHz     | 20 MHz                                    |
| 802.11n           | 100–600 Mbps（常見 150–300 Mbps）            | 目前裝機量最多                | 2.4 與 5 GHz | 40 MHz（若受 802.11g／a channel 干擾則退回 20 MHz） |
| 802.11ac（Wi-Fi 5） | 433 Mbps–6.93 Gbps（常見 433 Mbps–1.3 Gbps） | 目前銷售主流                 | 5 GHz       | 80 MHz、160 MHz                            |
| 802.11ax（Wi-Fi 6） | 講義：Wi-Fi 6 為 9.6 Gbps                    | 2019 推出，改善多裝置環境效率，日益普及 | —           | —                                         |
| 802.11be（Wi-Fi 7） | 理論最高 46 Gbps                             | 2024 推出                | —           |                                           |
##### Wifi 7 (802.11be)
關鍵技術
- **MLO (Multi Link Operation)**
	- 裝置與 AP 間同時跨 2.4/5/6 GHz建立多條 link，可以透過動態切換跟 Link Aggregation 提升 Throughput
- **Puncturing**
	- 遇到干擾時，允許 AP 將干擾部分「打洞」，其餘頻寬人可使用

#### MIMO (Multiple-Input Multiple Output)
AP 在同 Channel 內用多支天線傳多個訊號，每個訊號稱 **Spatial Stream** ，兩個訊號到達時間不同，利用時間差分解圖
- BeaMforming：波束成形，多個天線聚焦特定方向，降低其他方向干擾

#### Wireless Mesh Networking（802.11a）
- 沒有 Ethernet （Distribution System），Frame 由 AP 與無線主機轉送
#### 攻擊者類型與 TJX

|     | War Driver                   | Drive - by hacker    |
| --- | ---------------------------- | -------------------- |
| 位置  | 在建築內                         | 在建築外                 |
| 動作  | 收集 AP 資料（SSID、訊號強度、安全設定）可能公開 | 同樣收集，並讀取訊息發送繞過防火牆的攻擊 |
| 合法  | 合法                           | 非法                   |

### Wifi Security

| 標準                                         | 特性                                                                                      |
| ------------------------------------------ | --------------------------------------------------------------------------------------- |
| WEP<br>(Wired Equivalent Privacy)          | 串流金鑰 = IV($24$bits 隨機數)+Shared key (40 Bits: 固定)<br><br>全體共用同一把不能自動變更的 key (shared key) |
| WPA $\in$ 802.11i<br>(Wifi Protect Access) | 串流金鑰 = IV($40$ bits) + Shared key ($128$ bits)<br><br>為了取代 WEP，串流金鑰會 RC4 加密             |
| WPA2 `802.11i`                             | 透過 AES-CCMP  加密<br><br>note: <br>AES-CCMP是 block cipher<br>RC4是 stream cipher           |
#### Two mode of `802.11i`

|                     | PSK Mode           | `802.1X` mode                      |
| ------------------- | ------------------ | ---------------------------------- |
| Wi-Fi Alliance Name | Personal mode      | Enterprise Mode                    |
| 適用                  | 家庭、小公司<br>（單一 AP ） | 大規模公司<br>（多AP）                     |
| 認證方式                | Pre-Shared Key     | Authentication Server上的 Credential |

##### PSK 
所有裝置用相同的 PSK (Pre-Shared Key, AP passphrase 產生) 做驗證，AP 認證完給主機各自的 session key

- 弱點：PSK 可能外洩給未授權者，員工容易分享給未授權的人。PSK 由 passphrase 產生，passphrase 至少 20 個字元。

##### 802.1X 
Port-based Access Control，認證前 Authenticator AP 只允許認證封包 (EAPOL, EAP over LAN)，通過 Authentication Server 認證後 controlled port 才開放一般流量
![[Pasted image 20261211124757.png]]
- 無線環境下，透過 TLS (`EAP-TLS`) 保護中間訊息交換（Supplicant ↔ Authenticator, Authenticator ↔ Authentication Server）

##### Rogue AP 與 Evil Twin

|             | Rogue AP                                        | Evil Twin AP                               |
| ----------- | ----------------------------------------------- | ------------------------------------------ |
| 攻擊方式        | 員工將私人 AP 接進內網                                   | 冒充合法 AP 的假 AP（複製 `SSID` / `BSSID`） ，誘使他人連線 |
| `802.11i`防禦 | 無法<br>只保護 Client 與 AP 之間，AP 接入內網可以自設 SSID 與 PSK | 無法<br>EAP 驗證依造 User 依 SSID 調用的認證設定檔        |

### WiFi Direct
- 透過在裝置內加入軟體定義的 AP 功能作為 GO(Group Owner)，來 DHCP, 轉送..，不用無線接入點 AP
- 讓裝置能夠直接資料交換。ex. 檔案傳輸，列印檔案

### 分貝（必考計算）

- 公式：dB = 10·log₁₀(P2/P1)。衰減為負值，放大為正值。
- 講義例：30 mW 降到 10 mW 是 10·log₁₀(1/3) = **−4.77 dB**；40→10 mW 是 −6.02 dB；10→30 mW 是 +4.77 dB。


$$dB = 10 \log_{10}\left(\frac{P_2}{P_1}\right)$$

| 倍數                                   | 近似 dB                       |
| ------------------------------------ | --------------------------- |
| 2 / 4 / 8 / 16 / 32                  | +3 / +6 / +9 / +12 / +15    |
| 1/2 / 1/4 / 1/8                      | −3 / −6 / −9                |
| $10 / 100 / 1,000 / 10,000 / 100,000 | +10 / +20 / +30 / +40 / +50 |
| 1/10 / 1/100 / 1/1,000               | −10 / −20 / −30             |


- dBm：P1 固定為 1 mW。4 mW = 6 dBm，10 mW = 10 dBm，10 W = 40 dBm，0.5 mW = −3 dBm。

#### 短距離無線技術

| 技術                   | 特性                                                                                                                     |
| -------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| Bluetooth            | PAN (`802.15.1`)，短距離無線通訊標準，裝置可以直接通訊，傳統最高 3Mbps，距離 10m，有 profile 不用對每對裝置特別設定<br><br>note: `piconet`: 1 master + 7 slave |
| High-speed Bluetooth | 可以切換到 `802.11`速度更快距離更遠                                                                                                 |
| Bluetooth smart      | 讓沒有 OS 的裝置互動，為 IoT 設計                                                                                                  |
| Zigbee               | PAN（`802.15.4`），幾乎一直關機的感測器網路，強調低價位、低耗電                                                                                 |
| RFID                 | Tag 沒有電源，掃描透過 RFID Reader 能量回復（RFID Reader $\rightarrow$ 天線 $\rightarrow$ tag）                                         |
| NFC                  | $\in$ RFID，是 RFID 應用之一，設備之間極近距離通訊（4 cm）                                                                                |
