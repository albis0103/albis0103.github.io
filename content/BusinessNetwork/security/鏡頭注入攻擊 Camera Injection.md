
## 定義

鏡頭注入攻擊是在影像擷取管線（capture pipeline）中，用偽造的影像串流取代實體鏡頭感測器的輸出，讓人臉辨識或活體偵測誤以為收到的是真實鏡頭畫面。

與呈現攻擊（Presentation Attack）的差異：

| |呈現攻擊|注入攻擊|
|---|---|---|
|攻擊位置|鏡頭前（感測器之前）|感測器之後（資料通道）|
|手法|照片、螢幕重播、3D 面具|虛擬鏡頭、hook、硬體擷取卡、API 直送|
|影像特徵|帶有螢幕摩爾紋、反光、材質瑕疵|可為無瑕疵的數位合成影像|
|標準|ISO/IEC 30107（PAD）|CEN/TS 18099（注入攻擊偵測）|

傳統 PAD 模型是針對「對著鏡頭拿東西」的痕跡訓練的，對注入的乾淨數位影像沒有針對性。

## 注入點（依管線層級）

1. **虛擬攝影機**：以 OBS Virtual Camera 之類的驅動註冊成 DirectShow、V4L2、AVFoundation 裝置，應用程式列舉裝置時視為一般鏡頭。
2. **模擬器或 root 裝置**：Android 模擬器以影片檔取代相機輸入，或用 Frida、Xposed 等框架 hook Camera2/CameraX API，在回呼中替換影格。
3. **硬體層**：攻擊裝置經 HDMI 擷取卡或 UVC 轉換器接入，主機端看到的是標準 USB 相機。
4. **瀏覽器 / WebRTC**：覆寫 `getUserMedia`、瀏覽器擴充套件，或修改過的瀏覽器，直接替換 `MediaStream`。
5. **傳輸層 / API**：繞過客戶端，將偽造影像或影片直接送到 eKYC 後端，或做中間人替換與重放。

## 內容來源

- 預錄影片重放。
- 即時換臉（如 DeepFaceLive 類的 real-time face swap）。
- 人臉重演（reenactment），以攻擊者自身動作驅動目標人臉。

即時生成方式可以回應「眨眼、轉頭、張嘴」這類固定的動作挑戰，因此動作式活體偵測對它的防禦力有限。

## 防禦機制

**1. 裝置與執行環境完整性**

- Android Play Integrity API、iOS App Attest。
- root、越獄、模擬器、hook 框架偵測，以及 App 完整性與反除錯。

**2. 鏡頭來源驗證**

- 檢查裝置名稱、廠商 ID、支援解析度與幀率組合，排除已知虛擬鏡頭。
- 這類特徵可被偽造，只能作為一層訊號。

**3. 擷取內容簽章**

- 以 TEE 或 Secure Enclave 內的硬體金鑰對影格簽章，後端驗證。
- 這是根本性的解法，但取決於 SoC 與作業系統是否提供安全相機路徑，目前普及度低。

**4. 挑戰—回應綁定（Challenge-Response）**

- 後端產生不可預測的 nonce，例如螢幕閃爍的色彩序列。
- 驗證人臉反射光與該序列在時間上是否吻合（如 iProov 的 Flashmark、FaceTec 的做法）。
- 預錄影片無法通過。即時生成管線若延遲夠低，理論上仍可嘗試，但成本高。

**5. 後端串流分析**

- 偽造痕跡偵測：頻域異常、時序不一致、rPPG（遠端光體積變化訊號）。
- 感測器指紋：PRNU 雜訊、編碼與壓縮歷史、影格時間抖動。
- 這是攻防軍備競賽，單獨使用不可靠。

**6. 通道保護**

- TLS 憑證綁定（pinning）、session 與 nonce 綁定、防重放。
- 用來防範 API 層直送與中間人注入。

**7. 風險評分**

- 裝置指紋、行為訊號、IP 與地理資訊。
- 高風險交易加人工覆核或額外因子。

## 實務重點

- 純軟體客戶端無法在不受信任的終端上證明「影像來自實體鏡頭」。可靠的防禦至少要結合裝置完整性、挑戰—回應綁定與後端分析三層，缺一層就有對應的繞過路徑。
- 評估 eKYC 或活體產品時，應確認它是否通過 CEN/TS 18099 這類注入攻擊偵測的第三方測試，只有 ISO 30107 PAD 認證不足以證明具備注入防禦。

這個主題需要引用特定法規或標準條文時，我可以再查證最新版本。

### 注入點
不是竄改 system call 本身，主要是在**裝置抽象層**把影像的「生產者」換掉。應用程式照常呼叫相機 API，OS 照常回傳影格，只是這些影格不是來自感測器。

## 以 Linux 為例的正常路徑

```
感測器 → UVC 驅動（kernel）→ /dev/video0（V4L2 節點）
      → open / ioctl(VIDIOC_DQBUF) / mmap → 使用者空間應用程式 / 瀏覽器 getUserMedia
```

應用程式只看得到 `/dev/video0` 這個介面，無法從介面本身分辨背後是實體鏡頭還是別的東西。

## 各注入點在這條路徑上的位置

**1. 在裝置節點層取代（最常見）**

- 以 v4l2loopback 為例，這個 kernel 模組會建立一個假的 `/dev/videoN`。
- 攻擊端的程序用 `write()` 把影格寫進去，讀取端（目標 App）照常用 `ioctl`/`mmap` 讀出。
- 兩端的 syscall 都是合法、正常的，只是裝置背後的 producer 變成另一個程序。
- Windows 對應的是 DirectShow filter 或 Media Foundation 的虛擬相機（Frame Server）。macOS 對應的是 CoreMediaIO 的 Camera Extension。

**2. 在 API / 框架層 hook**

- 這一層才是動到呼叫本身。Android 上對 Camera2/CameraX 的回呼用 Frida、Xposed 等 hook，在影格交給 App 前替換內容。
- Linux 上也有類似做法：以 `LD_PRELOAD` 或 ptrace 攔截 `ioctl`，改寫回傳的 buffer。
- 這是少數真正落在「syscall / 函式呼叫」層級的變體，但它攔截的是 App 行程內的呼叫，不需要改 kernel。

**3. 在 HAL / 系統映像層（模擬器、已 root 裝置）**

- Android 的 Camera HAL 負責與硬體溝通。模擬器直接把 HAL 的輸入設成影片檔或虛擬場景。
- 對 App 而言，這和真實裝置的 Camera2 API 沒有差別。

**4. 在應用層（瀏覽器 / WebRTC）**

- JavaScript 覆寫 `navigator.mediaDevices.getUserMedia`，回傳一個由 canvas 或 video 元素產生的 `MediaStream`。
- 這層完全在使用者空間，不碰 OS。

**5. 在感測器之外的實體鏈路**

- HDMI 擷取卡或 UVC 轉換器，對 OS 而言就是一支真的 USB 相機，驅動與 syscall 完全正常。
- 只能靠內容分析或挑戰—回應綁定偵測，裝置層沒有異常可抓。

**6. 在傳輸層**

- 跳過相機堆疊，直接向 eKYC 後端 API 送出偽造資料，不需要任何相機路徑。

## 這代表什麼

- 越往下（硬體、HAL、虛擬裝置），對 App 越透明，App 端的環境檢查越難抓到。
- 越往上（API hook、JS 覆寫），App 越有機會偵測，例如檢查函式是否被改寫、偵測 hook 框架、核對 `MediaStreamTrack` 的 label 與 settings。
- 因此防禦無法只靠「檢查 syscall」，必須在影像內容與後端綁定上做驗證。這是上一則提到的挑戰—回應與擷取簽章的原因。