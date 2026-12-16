### 需求分析
：Elicitation → Analysis → Specification → Validation

| 步驟               | 說明          |
| ---------------- | ----------- |
| 擷取 Elictation    | 像利害關係人取的需求  |
| 分析 Analysis      | 找出模糊處、遺漏、衝突 |
| 規格化 Spcification | 寫成可驗證文件     |
| 確認 Validation    | 檢查是不是符合客戶需求 |
### 邏輯設計：系統怎麼切分
定設計目標 → 判斷系統類型 （互動式、事件驅動、資料轉換） → 架構風格（MVC, ...）→ 切子系統 → 定義子系統間介面 → 審查


| 原則                     | 定義            |
| ---------------------- | ------------- |
| Design for change      | 隔離預期會變動的部分    |
| Separation of Concerns | 不同職責放不同模組     |
| Information Hiding     | 模組只公開介面       |
| high cohesion          | 模組內元素服務同一職責   |
| Low coupling           | 模組間相依性很少      |
| KISS                   | 在滿足需求方案中選最簡單的 |
### 細部設計
1. 挑一個 scenario用 sequence diagram 畫出物件間互動
2. 職責指派：決定方法放在哪個（Controller, Expert, Creator）
3. 設計類別圖
4. UI 設計
5. 設計審查
6. 邊界條件