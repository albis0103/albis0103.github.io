
### Swim Lane 
[[System Methodology]]
##### Waterfall 
- 一系列階段活動，每階段產出 Artifact 作為下一階段輸入。
- 流程：需求分析 → 系統設計 → 實作 → 測試 → 維護 ，嚴格順序不回頭
![[Pasted image 20261214231118.png]]
### Scrum
- 以 Agile 為原則做快速迭代系統開發
- 流程：product backlog  → sprint planning  → sprint  → sprint diary standup  → sprint review  → retrospective
![[Pasted image 20261214231458.png]]

#### Waterfall v.s. Scrum
（用 Agile Principle 去想）

|      | Waterfall | Scrum      |
| ---- | --------- | ---------- |
| 需求依賴 | 高，決定後續流程  | 低，客戶高度互動   |
| 交付   | 里程碑或文件    | 可運作軟體      |
| 流程   | 循序、不回頭    | 迭代增量， 快速應變 |
| 顧客參與 | 低，依賴初期合約  | 高，全程參與     |

### Requirement
[[Requirement]]
##### 需求
1. Elicitation：收集需求
2. Analysis：針對模糊的地方建立分析模型（Use Case, Activity...），用來推倒需求、限制，評估高優先需求與可行性
3. Specification：撰寫 SRS
4. Validation：審查 Use Case
![[Pasted image 20261217210335.png]]
#### 敏捷需求截取
四原則：
- 客戶協作、使用者主動參與
- 需求只抓高層次，細節柳給迭代
- Good enough is enough 夠用就好
- Just barely enough modeling 剛好夠用的建模

|     | SDLC                               | Agile                               |
| --- | ---------------------------------- | ----------------------------------- |
| 成本  | 需求分析長佔 15% 以上<br><br>原因：需求定案後要改成本高 | 很少，6 ~ 12 個月的專案只佔幾週<br><br>迭代短，改需求快 |
| 產出  | 完整 SRS                             | 高優先需求清單                             |
泳道圖要畫敏捷版：沿用上面那張，客戶泳道全程參與，Specification 改成「高優先需求清單」，Validation 後加迭代迴圈「下一個迭代再細化需求」。
![[Pasted image 20261223112953.png]]
##### 邏輯設計
[[邏輯設計與細部設計]]
：定目標 → 判斷系統類型 → 選架構風格 → 切子系統 → 定子系統介面 → 審查

##### 細部設計：User 只評估 UI
1. 物件互動建模（scenario → sequence diagram）
2. 職責指派（Controller / Expert / Creator）
3. 設計類別圖
4. UI 設計（含使用者評估）
5. 設計審查（correct, complete, consistent, realistic, readable）
6. 邊界條件
![[Pasted image 20261217224229.png]]
### Design Pattern
[[Design Pattern]]

| 類別         | Pattern   | 一句話                                   |
| ---------- | --------- | ------------------------------------- |
| Creational | Factory   | Object creation，物件實力化不用寫死具體類別         |
| Structural | Adapter   | Interface capatibility，把不相容介面轉成用戶預期介面 |
| Structural | Composite | recursive who-part 關係，相同介面處理單元、複合介面   |
| Behavioral | Strategy  | 一群可互換的 Algorithm，Client 選擇            |
| Behavioral | State     | 將狀態封裝成類別，物件行為隨狀態改變                    |
| Behavioral | Observer  | 一對多通知，主題不在依賴訂閱者                       |
#### Stub 與 RandomKeyGenerator
[[Strategy Pattern - Key generator Example]]
```java
public class KeyGeneratorContext {
	 // ..... 前面不重要，random 是隨機生成 key
	public byte[] getKey() {
		if (isTesting) {
			return new byte[] {1, 2, 3, 4};
		} else {						 
			byte[] key = new byte[32];
			random.nextBytes(key);
			return key;
		}
	}
}
```
- `getKey()` 這個 algorithm 違反 open-close principle
**solution**
![[Pasted image 20261209104838.png]]
Strategy pattern 缺點：
- 會產生較多的 class
- 所有 algorithm 必須符合相同的 interface，都要實作相同的 interface

### Test Technology
[[Testing]]

| 方法                                   | Test Model                                                                                                           | Test Case Generation                                               | Test Coverage Critera           |
| ------------------------------------ | -------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------ | ------------------------------- |
| Equivalence Partitioning<br><br>（黑箱） | Equivalence Class<br><br>輸入輸出用等價類區分有效與無效                                                                             | 每個 partition 一個案例                                                  | 覆蓋所有 partition                  |
| Boundary Value<br><br>（黑箱）           | Partition 邊界值                                                                                                        | 在邊界值上取值做案例<br><br>ex. 範圍: $(a,b)$測試：<br>$a-1, a, a+1, b-1, b, b+1$ | 覆蓋所有邊界值                         |
| Cause-Effect<br><br>（黑箱）             | Cause Effect Diagram, Decision Table<br><br>用魚骨圖列出 Decision Table 的 Rule，並計算 Count                                   | 每個 Rule 倒出案例                                                       | 1. 覆蓋所有Rule<br>2. Rule count 完整 |
| Basic Path<br><br>（白箱）               | flow graph<br><br>將程式轉成流程圖，計算cyclomatic complexity $V(G)$ 找獨立路徑                                                      | 每個獨立路徑一個測試案例                                                       | 涵蓋所有獨立路徑<br>（100% basic path）   |
| Use Case - based<br>                 | Requirement Traceability Matrix,<br>Use case Scenario,<br><br>透過 RTM 建立滿足所有需求的 Use Case，生成每個 Use Case 主要、次樣 Scenario | 每個 Use Case Scenario 填值為測試案例                                       | 涵蓋所有 Use Case Scenarios         |
| Web testing                          | O.O Web Model<br><br>將 web 頁面所有元素（page, form, link）是為物件建立 Object Diagram                                             | 樹中每條路徑為測試案例                                                        | 涵蓋所有 edges                      |

### Software Testing in Life Cycle
[[Testing]]
![[Pasted image 20261217221833.png]]

| 測試                   | 階段                           | 執行人員    | 目的                                                 | 驗收條件             |
| -------------------- | ---------------------------- | ------- | -------------------------------------------------- | ---------------- |
| Unit                 | Implement                    | 開發者     | 開發者測試自己寫的 **CUT**<br>（Class, Component, Code Test） | 測試全部通過           |
| Integration          | System Design                | 開發、測試人員 | 測試**介面與元件之間相互行為**，驗證系統設計                           | 介面互動正常           |
| Acceptance           | System Requirement<br>       | 客戶      | 向顧客展示**軟體滿足其需求**                                   | 驗收通過，回饋被處理       |
| System               | System Engineer              | 測試團隊    | 確認系統滿足系統需求與限制<br>（性能、壓力、安全、接受度）                    | 高優先需求全全部通過       |
| Recovery             | System Engineer              | 測試人員    | 強迫系統失效，檢查**安全恢復能力**                                | 回復正常，人工復原修復時間正常‘ |
| Performance / Stress | Non - Functional Requirement | 測試團隊    | 測試系統**回應時間、吞吐量**，已經**負載承受能力**                      | 達到指定非功能需求        |
| Security             | Non - Functional Requirement | 安全測試團隊  | 測試**攻擊者可利用的漏洞**                                    | 已知漏洞被驗證、修復       |
| Regression           | 修改後                          | 開發、運維人員 | **修改後仍滿足系統測試需求**效能、壓力、安全、恢復                        | 既有測試全過           |
![[Pasted image 20261218144554.png]]
### WBS 
[[WBS Work Breakdown Structure]]
![[messageImage_1797953083976.jpg]]
ex. Testing WBS

| 任務    | 前提                   | 主要工作                    | 品質驗證   |
| ----- | -------------------- | ----------------------- | ------ |
| 測試計劃  | 需求文件完成               | 決定測試範圍、時程               | 測試計劃審核 |
| 測試環境  | 計劃確定                 | 準備測試環境、資料、Driver / Stub | 環境穩定   |
| 案例設計  | 需求與設計文件完整            | 選擇測試技術，設計情境跟預期結果        | 涵蓋所有需求 |
| 單元測試  | 程式可以執行               | CUT 測試                  | 測試全過   |
| 整合測試  | 子功能, Diver / Stub 完成 | 測試介面互動                  | 互動正常   |
| 驗收測試  | 整合測試通過               | 客戶正常使用驗收                | 驗收通過   |
| 系統測試  | 驗收通過                 | 測試恢復、效能、壓力、安全           | 達到系統需求 |
| 回歸與結案 | 修改完成                 | 重跑既有測試，寫結果報告            | 既有測試全過 |




Example : 線上購票系統 WBS

|          |               |                   | 購票系統專案      |                    |                   |            |
| -------- | ------------- | ----------------- | ----------- | ------------------ | ----------------- | ---------- |
| Activity | ==🟠需求截取==    |                   | ==🟡系統設計==  |                    | ==🟢測試==          |            |
| Task     | ==🟠訪談 User== | ==🟠寫 Used Case== | ==🟡劃分子系統== | ==🟡設計 DB Schema== | ==🟢寫 Test Case== | ==🟢系統測試== |
建立順序： Bottom up （列出 all Task $\rightarrow$ Activity）


### USB 個案

```
情境
2007 年，一家跨國 USB 隨身碟經銷公司，長期為零售通路的失竊問題付出高昂成本（那個年代 4GB的隨身碟可以賣到三千台幣，體積小小的很容易失竊，每次有人要看商品都要專人看管，很麻煩）。該公司現在擁有一項技術：任何一片隨身碟都可以在製造階段，透過 PC 上一般的 USB 埠以一組密碼鎖住；售出時，再由零售商櫃檯 PC 上一般的 USB 埠解鎖。鎖碼與解碼密碼之間的對應可由演算法直接計算，不需要查表。
這家公司希望為其 USB 業務建立一套全球性的基礎架構，以降低配銷成本：

1. 所有鎖碼由該公司統一管理。製造商必須註冊，並下載其所生產、將由本公司經銷之每一片隨身碟的鎖碼。

2. 製造商每週必須回報其鎖碼使用情形。

3. 全球連鎖零售商單一門市的資訊設備假設如下：

(a) 三十個櫃檯，每個櫃檯一台跑 Linux 的低成本 PC。零售商不願意維護這些 PC。

(b) 門市內有一台中央伺服器。

(c) 門市內以 Wi-Fi 連接各櫃檯 PC 與中央伺服器，連線並不穩定。

(d) 門市中央伺服器與經銷公司主機之間，可以建立安全連線。

4. 每一家門市必須定期將所有解鎖動作回報給經銷公司。

5. 本題假設該連鎖零售商全球共有 300 家門市。
```
#### WBS ：分析、設計、實作、測試
![[Pasted image 20261216231327.png]]

| Task     | 前提     | 主要工作                     | 品質確認         |
| -------- | ------ | ------------------------ | ------------ |
| 需求收集     | 了解銷售流程 | 與經銷商、製造商討論鎖碼管理與分發        | 跟相關人員確認初稿    |
| 環境分析     | 需求初稿   | 了解 300 * 30 個 PC WiFi 情況 | 需求審查         |
| 架構設計     | 需求通過   | 跨國分區、可擴展、安全性             | 架構審查、追朔非功能需求 |
| 介面與資料庫設計 | 架構完成   | 鎖碼資料庫、製造商、門市介面           | 設計審查         |
| 鎖碼算法     | 加密規格確定 | 寫鎖、解碼對應演算法               | 單元測試         |
| 分發與回報    | 算法完成   | 下載鎖碼、每週回報、               | 整合測試         |
| 功能與整合測試  | 子系統能運作 | 測加解鎖、斷線重連                | 案例全過         |
| 安全與驗收    | 系統完成   | 安全測試、使用者驗收               | 高優先權全過       |
安排原則：依生命週期分解、前一階段產出是下階段前提，每階段有可驗證產出，高風險項目優先（鎖碼安全、斷線）
#### 邏輯設計
設計原則：
- 櫃檯軟體越小越好（separation of concern, low coupling），邏輯放總部
- 鎖碼獨立模組（information hiding, design for change）

| Step         | 說明                                                                         |
| ------------ | -------------------------------------------------------------------------- |
| 設定目標         | 安全（鎖碼不外洩）、<br>可靠（WiFi 不穩）、<br>低運維（零售商不用維護）、<br>可擴展（300 店 30 台 PC）、<br>全球適用 |
| 系統類型         | Client - Server (門市，總部跨網路服務)<br>Object-persistence 需求（鎖碼、解碼）               |
| 架構風格         | Client - Server + N-tier<br>Persistence framework 隔離 DB，門市伺服器當緩衝，先暫存在轉送    |
| 切子系統及子系統介面功能 | 制造端：註冊、下載鎖碼、鎖定、回報<br>總部：鎖碼管理、製造商註冊、回報<br>門市：解鎖紀錄緩衝、轉送、PC管理<br>櫃檯 PC ：只解鎖   |
| 審查           | 每個設計目標可追朔到 Used case                                                       |
![[Pasted image 20261217114057.png]]
#### 細部設計（櫃檯解鎖 USB 為例）
1. 物件互動：由鎖碼算解鎖碼，紀錄解鎖，送出紀錄
2. 職責指派：[[Design Pattern]]

| pattern    | 職責                            | 使用                 |
| ---------- | ----------------------------- | ------------------ |
| controller | 接收 GUI 的請求不是 `Unlock`的責任      | `UnlockController` |
| Expert     | 會需要其他計算加解鎖的資料，不應該 `Unkock` 負責 | `KeyAlgorithm`     |
| Creator    | 建立紀錄應該不應該是 `Unlock` 負責        | `RecordBuffer`     |
3. 設計 Class Diagram
![[Pasted image 20261217012134.png]]