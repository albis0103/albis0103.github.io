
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
#### 產品銷售系統（catalog, product, unit）

| Pattern   | 用在哪                        | 說明                                                                           |
| --------- | -------------------------- | ---------------------------------------------------------------------------- |
| Strategy  | 價格計算（折扣價格、運費價格..）          | 若用 `if-else`，每新增一種算法都要修改原類別。Strategy 將各算法封裝成實作同一介面的類別，可在執行期間替換               |
| Observer  | 貨到通知功能（SMS、APP通知）          | 補貨通知與通知管道是一對多相依，透過 Observer 解耦自動通知                                           |
| Composite | 商品種類（3C 種類可以包含電腦子類跟單一滑鼠商品） | `catelog` 3C 包含子 `catelog` 電腦 跟 `product` 產品，是 recursive 關係，透過同個介面操作單一產品跟子類別 |
![[Pasted image 20261215111509.png]]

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

| 測試                   | 階段                           | 執行人員    | 目的                                             | 驗收條件       |
| -------------------- | ---------------------------- | ------- | ---------------------------------------------- | ---------- |
| Unit                 | Implement                    | 開發者     | 開發者測試自己寫的 CUT<br>（Class, Component, Code Test） | 測試全部通過     |
| Integration          | System Design                | 開發、測試人員 | 測試介面與元件之間相互行為，驗證系統設計                           | 介面互動正常     |
| System               | System Engineer              | 測試團隊    | 確認系統滿足系統需求與限制                                  | 高優先需求全全部通過 |
| Performance / Stress | Non - Functional Requirement | 測試團隊    | 測試系統回應時間、吞吐量，已經負載承受能力                          | 達到指定非功能需求  |
| Security             | Non - Functional Requirement | 安全測試團隊  | 測試攻擊者可利用的漏洞                                    | 已知漏洞被驗證、修復 |
| Acceptance           | System Requirement           | 客戶      | 向顧客展示軟體滿足其需求                                   | 驗收通過，回饋被處理 |
| Regression           | 修改後                          | 開發、運維人員 | 修改後仍滿足系統、效能、安全需求                               | 既有測試全過     |

### WBS 
[[WBS Work Breakdown Structure]]
Example : 線上購票系統 WBS

|          |               |                   | 購票系統專案      |                    |                   |            |
| -------- | ------------- | ----------------- | ----------- | ------------------ | ----------------- | ---------- |
| Activity | ==🟠需求截取==    |                   | ==🟡系統設計==  |                    | ==🟢測試==          |            |
| Task     | ==🟠訪談 User== | ==🟠寫 Used Case== | ==🟡劃分子系統== | ==🟡設計 DB Schema== | ==🟢寫 Test Case== | ==🟢系統測試== |
建立順序： Bottom up （列出 all Task $\rightarrow$ Activity）