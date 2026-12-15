

兩者都是 802.11i 取得 **PMK** 的方式，PMK 之後都進入相同的 4-Way Handshake 導出 PTK。差別在於 **PMK 如何產生、誰持有、如何驗證身分**。

## 1. PSK（Pre-Shared Key，WPA2-Personal）

**PMK 導出**

PMK = PBKDF2(HMAC-SHA1, passphrase, SSID, 4096, 256 bits)

- 所有裝置共用同一個 passphrase，因此**同一 SSID 下所有 STA 的 PMK 相同**
- 也可直接設定 64 個 hex 字元（256 bits）作為 PMK
- 沒有獨立的認證階段：STA 能否完成 4-Way Handshake（MIC 驗證通過）即等同「知道 PSK」

**特性**

- 不需要認證伺服器，部署簡單
- 身分以「持有金鑰」為準，無法區分個別使用者
- 撤銷單一使用者存取權，必須更換 passphrase 並重新設定所有裝置
- 知道 PSK 的內部使用者，只要錄到另一台裝置的 4-Way Handshake，即可算出其 PTK 並解密其流量（PTK 由 PMK、雙方 MAC、雙方 Nonce 決定，Nonce 在明文中可見）
- 離線字典攻擊：擷取一次 Handshake 後，可離線猜測 passphrase 並以 MIC 驗證

## 2. 802.1X（WPA2-Enterprise）

**三方角色**

|角色|實體|功能|
|---|---|---|
|Supplicant|STA|請求存取|
|Authenticator|AP|控制埠（Controlled Port）開關，轉送 EAP 訊息|
|Authentication Server|RADIUS|執行 EAP 認證並決定授權|

**流程**

1. STA 關聯（Association）後，AP 的 Controlled Port 關閉，僅允許 EAPOL 通過（Uncontrolled Port）
2. STA 與 AS 之間以 **EAP** 交換（EAPOL 承載於 STA↔AP，RADIUS 承載於 AP↔AS）
3. 認證成功後，AS 與 STA 雙方各自由 EAP 方法導出 **MSK**（Master Session Key）
4. AS 將 MSK 經 RADIUS Access-Accept 傳給 AP；PMK 取 MSK 的前 256 bits
5. AP 與 STA 以該 PMK 執行 4-Way Handshake
6. 成功後 Controlled Port 開啟

**EAP 方法**

|方法|伺服器憑證|客戶端憑證|內部認證|
|---|---|---|---|
|EAP-TLS|是|是（雙向憑證）|無|
|PEAP|是|否|通常 MSCHAPv2，於 TLS 隧道內|
|EAP-TTLS|是|否|PAP、CHAP、MSCHAPv2 等，於 TLS 隧道內|

**特性**

- **每位使用者（每個 session）有獨立 PMK**，STA 之間無法由 Handshake 互相推導金鑰
- 可依帳號撤銷、設定 VLAN／ACL 等授權屬性
- 支援雙向認證（STA 驗證伺服器憑證，防止 Evil Twin；前提是 STA 正確驗證憑證）
- 需要 RADIUS 與（通常）PKI，部署與維運成本較高

## 3. 核心差異整理

|項目|PSK|802.1X|
|---|---|---|
|PMK 來源|passphrase 導出|EAP 之 MSK 導出|
|PMK 唯一性|全體共用|每 session 獨立|
|身分識別|無（僅持有金鑰）|有（帳號／憑證）|
|基礎設施|無|RADIUS（＋PKI）|
|撤銷單一使用者|需更換 PSK|停用該帳號／憑證|
|內部使用者竊聽他人|可（錄到 Handshake 即可）|不可|
|離線字典攻擊|可針對 passphrase|取決於 EAP 方法（PEAP/MSCHAPv2 若憑證驗證不當則有風險）|
|適用場景|家用、小型辦公室|企業、校園（如 eduroam）|

## 4. 補充：802.11i 之外的演進

- **WPA3-Personal** 以 SAE 取代 PSK 的直接導出方式，抵抗離線字典攻擊並提供 forward secrecy
- **WPA3-Enterprise** 在 802.1X 基礎上提供更強的密碼套件選項（192-bit 模式）
- 兩者皆要求 **802.11w（PMF）**

需要的話，我可以進一步展開 EAP-TLS 的訊息流程或 MSK 到 PMK 的導出細節。