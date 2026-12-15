### Catching video injection 
- 透過對 bowser 的 camera API (`getUserMedia`) 不斷發出挑戰查看 Camera 資訊
- 感測器與 Driver 只支援幾種輸出
	- $640\times360, 1280\times720, 1920\times1080$
	- 要求特定高度 $3001$ 硬體沒有對應格式，給最接近最大模式
- .**模擬器或 root 裝置**：Android 模擬器以影片檔取代相機輸入，或用 Frida、Xposed 等框架 hook Camera2/CameraX API，在回呼中替換影格。
	- 那要偵測深偽？[[鏡頭注入攻擊 Camera Injection]]

### 臉部生理訊號
- 從臉部多個區域收集 rPPG 訊號，比較不同區間PSD相關性，透過 CNN 分類
### 唇形聲音防偽
透過多模態比唇形與聲音是否同步