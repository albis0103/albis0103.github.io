Software testing 是動態驗證的技術，證明軟體滿足需求跟限制
#### 目的
- 以找出錯誤為目的執行程式
- 好的測試案例有高機率找出尚未發現錯誤的案例
- 成功的測試是挖出新測試，通過不算成功

#### 測試不是什麼
- 測試是找與邏輯錯誤，不是語法錯誤，語法錯誤是 compiler 處理
- 只能顯示錯誤存在，不能表示錯誤不存在
- Testing 是發現錯誤， Debugging 是定位並修正錯誤，不屬於測試流程

#### Verification v.s. Validation

| Verification                                                                                                                        | Validation                                                                                                          |
| ----------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| Are we **build the project right**?<br>是否正確建構產品                                                                                     | Are we **build the right project**?<br>建構產品是否正確                                                                     |
| code 寫完後才進行動態測試，執行軟體。<br><br>規劃測試案例 (Test Case)。                                                                                    | 不直接執行軟體，以人工或自動化評估各階段工作產品。                                                                                           |
| 黑箱測試 Black Box<br>白箱測試 White Box<br>單元測試 Unit Testing<br>整合測試 Integration Testing<br>系統測試 System Testing<br>驗收測試 Acceptance Testing | 檢視 Inspection<br>結構化審查 Structured WalkThrough<br>主動審查 Active Review<br>包括 建構 (Configuration) 計劃、需求規格、設計規格、code、測試計劃 |
#### Inspection v.s Testing
![[Pasted image 20261207004936.png]]

| Inspection                   | Testing                        |
| ---------------------------- | ------------------------------ |
| 靜態                           | 動態                             |
| 驗證技術<br>Validation Technique | 確認技術<br>Verification Technuque |
| 可以檢查是否符合 coding standard     | 無法                             |
| 不能檢查非功能性需求                   | 可以                             |


### Testing Technology


| 方法                                   | Test Model                                                                                                           | Test Case Generation                                               | Test Coverage Critera           |
| ------------------------------------ | -------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------ | ------------------------------- |
| Equivalence Partitioning<br><br>（黑箱） | Equivalence Class<br><br>輸入輸出用等價類區分有效與無效                                                                             | 每個 partition 一個案例                                                  | 覆蓋所有 partition                  |
| Boundary Value<br><br>（黑箱）           | Partition 邊界值                                                                                                        | 在邊界值上取值做案例<br><br>ex. 範圍: $(a,b)$測試：<br>$a-1, a, a+1, b-1, b, b+1$ | 覆蓋所有邊界值                         |
| Cause-Effect<br><br>（黑箱）             | Cause Effect Diagram, Decision Table<br><br>用魚骨圖列出 Decision Table 的 Rule，並計算 Count                                   | 每個 Rule 倒出案例                                                       | 1. 覆蓋所有Rule<br>2. Rule count 完整 |
| Basic Path<br><br>（白箱）               | flow graph<br><br>將程式轉成流程圖，計算cyclomatic complexity $V(G)$ 找獨立路徑                                                      | 每個獨立路徑一個測試案例                                                       | 涵蓋所有獨立路徑<br>（100% basic path）   |
| Use Case - based<br>                 | Requirement Traceability Matrix,<br>Use case Scenario,<br><br>透過 RTM 建立滿足所有需求的 Use Case，生成每個 Use Case 主要、次樣 Scenario | 每個 Use Case Scenario 填值為測試案例                                       | 涵蓋所有 Use Case Scenarios         |
| Web testing                          | O.O Web Model<br><br>將 web 頁面所有元素（page, form, link）是為物件建立 Object Diagram                                             | 樹中每條路徑為測試案例                                                        | 涵蓋所有 edges                      |
|                                      |                                                                                                                      |                                                                    |                                 |


### Black Box
只依功能規格（輸入、輸出、行為）設計測試，不看內部結構
#### Equivalence Partitioning 等價類劃分
將輸入域切分多個等價類 (equivalence class)，彼此滿足等價關係（reflexive, symmetric, transitive），同類任意值程式處理的路徑相同
- 輸入條件可以為以下型態：特定值、區間值、集合、布林

| input                      | 劃分 equivalence class                    |
| -------------------------- | --------------------------------------- |
| 特定值                        | $1$個有效類<br>$1$個無效類                      |
| 區間值<br>$[a, b]$            | $1$個有效類（$a≤x≤b$）<br>$2$個無效類（$a<x, x>b$） |
| 集合<br>$\{v_1,\cdots,v_n\}$ | $n$個有效類<br>$1$個無效類                      |
| Boolean                    | $2$個有效類                                 |
#### BVA Boundary Value Analysis 邊界值檢查
用來補強 equivalence partitioning，取 partition 邊緣的值
- 範圍 $(a,b)$ ：測試取 $a,b$ 以及各自上下一格，即攝測試 $a-1,a,a+1,b-1,b,b+1$ 

#### Cause-Effect Testing
ex. `員工若獲得 10 % 加薪就留下。沒加薪時，要同時有升職與獨立辦公室才留。其餘是情況離職`
1. 列出 causes （輸入條件）與 effects（動作），各給編號，畫出 Cause-Effect Diagram

| 編號       | 內容      |
| -------- | ------- |
| Cause 1  | 10 % 加薪 |
| Cause 2  | 升職      |
| Cause 3  | 獨立辦公室   |
| Effect 1 | Stay    |
| Effect 2 | Quit    |
![[Pasted image 20261207122544.png]]
2.  建 decision table（Effect 反推整理成 rule）
	- $E1 = 1$，兩條路徑（$C1 = 1$: `Y,-,-` 或 $C2,C3 = 1$:  `N,Y,Y`）
	- $E2=1$，三種（$C2=0$: `N,N,Y`、$C3=0$: `N,Y,N` 或 $C2,C3=0$: `N,N,N`）

|                | Rule 1 | Rule 2 | Rule 3 | Rule 4 |
| -------------- | ------ | ------ | ------ | ------ |
| 10 % pay raise | Y      | N      | N      | N      |
| Promotion      | -      | Y      | Y      | N      |
| Own office     | -      | Y      | N      | -      |
| Stay           | x      | x      |        |        |
| Quit           |        |        | x      | x      |

2. 每條 rule 轉成一個 Test Case，計算 case count
	- Rule 1 : 2 個 `-` ：$2^2 = 4$
	- Rule 4：1 個 `-`：$2^1=2$
![[Pasted image 20261207123901.png|515]]

- 檢查
	- Completeness：各 rule 的 case count 總和要等於所有可能總和數$$4+1+1+2=2^3$$
	- Consistency：不能有兩條 rule 條件組合相同、動作不同

### White Box
#### Basic Path Testing
1. 先把程式轉成流程圖（flow graph）
	- Node：一條或多條連續順序陳述句，判斷條件為述詞節點（predicate node）
	- Edge：流向
	- Region：Edge 與 Node圍成的封閉區（cycle）
2. 計算循環複雜度（cyclomatic complexity）$V(G)$ 三種方式
	- $V(G) = E-N+2$
	- $V(G) = P+1$（$P$: 述詞節點）
	- $V(G)=$Region 數
3. 找出 $V(G)$ 條獨立路徑（Independent path）![[Pasted image 20261207175051.png]]
4. 針對每個獨立路徑設計測試案例
	- **Derive test cases to exercise the basis paths according to the required coverage criteria**

#### Condition testing
檢查程式的邏輯判斷條件，不只是條件內錯誤，也包括條件外錯誤
##### 條件類系
- **Simple condition**: 布林變數或關係運算式 `E1 <關係運算子> E2`
- **Compound Condition**: 簡單條件與 `AND`, `OR`, `NOT`, 括號組成

##### 錯誤類型

| Error                                                    | example      |
| -------------------------------------------------------- | ------------ |
| 布林運算子錯誤<br>incorrect, missing or extra boolean operators | `&&`寫成 \| \| |
| 布林變數錯誤                                                   |              |
| 括號錯誤（parenthesis error）                                  | 優先錯誤不同       |
| 關係運算子錯誤 (`<,>,==,<=,>=`)                                 | `<`寫成`≤`     |
| 算術運算子錯誤 (`+,-,*,/`)                                      | `a++`寫`a--`  |
##### Branch testing
對於 compound condition C，C 的 `true`與`false`分支，跟每個 simple condition 的 `true`與`false`都至少執行一次
- ex. `C = (a > 0) && (b > 0)`

| a   | b   | a > 0 | b < 0 | C   |
| --- | --- | ----- | ----- | --- |
| 1   | 1   | T     | T     | T   |
| 0   | 0   | F     | F     | F   |
限制：若正確邏輯為`||`，偵測不到
##### Domain testing
對每個布林式或關係式 `E1 <op> E2`設計 3 個測試
- `E1<E2, E1==E2, E1>E2`
- `&`布林式: `(t,t), (t,f),(f,t)`
- `^`布林式:  `(f,f),(f,t),(t,f)` 

#### Loop Testing
##### Simple loop
![[Pasted image 20261208013105.png]]
$n$ 為迴圈最大次數，測試下面案例

| 測試案例                  | 想偵測的錯誤              |
| --------------------- | ------------------- |
| 跳過整個 loop             | 初始值錯誤（`s=1`）        |
| 只通過 loop 1次           | 只執行一次就錯誤            |
| 通過 loop 2次            | 迴圈內部累加寫錯 `s = a[i]` |
| 通過 loop $m$ 次（$m<n$）  | 一般情況                |
| 通過 loop $n-1,n,n+1$ 次 | 邊界錯誤與越界存取           |
##### nested loop
測試方法：先讓最內部 loop 複雜化，單純外面的。再用不同test case往外複雜化

| 步驟                                                                                                                      |                    圖示                     |
| ----------------------------------------------------------------------------------------------------------------------- | :---------------------------------------: |
| 1. 從最內部迴圈開始，其他 loop 設為最小值，執行 simple loop 測試<br><br>2. 向外擴展，內層保持典型值（合法 $m$ 次），更外層一樣最小值，產生下個迴圈的測試，保持更外迴圈索引最小，直到由內向外完成所有測試 | ![[Pasted image 20261208014158.png\|156]] |

##### concatenated loop
兩個迴圈前後排列

| 步驟                                                                          | 圖示                                        |
| --------------------------------------------------------------------------- | ----------------------------------------- |
| 互相獨立：各自做 simple loop test<br><br>有依賴：兩個 loop 用同個 counter，要做nested loop test | ![[Pasted image 20261208015033.png\|107]] |

##### unstructured loop

| 測試方法                                                                | 圖示                                        |
| ------------------------------------------------------------------- | ----------------------------------------- |
| 用 `goto` 跳進或跳出迴圈形成的 loop，無法明確定義「迭代次數」。處理方式要先重構成`while` 或 `for` 在做測試 | ![[Pasted image 20261208015707.png\|138]] |

### Use-Case Based Testing
從系統的 Use Case推倒測試案例。每個 Use Case 描述一位 actor 如何完成一個目標，測試把這些情境全部走過，也稱為 scenario - based testing
1. 列出 Use Case 、是否滿足需求，透過 Requirement-Use Case Traceability Matrix，依最後一列分數決定優先權![[Pasted image 20261208223724.png]]
2. 根據每個 used case 所有路徑生成 Use Case Scenarios
	- 主要情境 Primary Scenario：Used Case 主要流程![[Pasted image 20261208224436.png|342]]
	- 次要情境 Secondary Scenario：罕見或例外情況![[Pasted image 20261208224447.png]]
3. 為每個 Scenario 設計測試案例 ![[Pasted image 20261208224623.png]]
4. 填具體資料到測試案例 ![[Pasted image 20261208224735.png]]

### Web testing
web application 許多頁面透過超連結、表單、Server程式(JSP, servlet等等)串再一起，要先建立結構模型去測試結構錯誤（連結失效、頁面到不了..）

1. 建立 Test model：透過 Generic web model（類別圖）套用特定網站建立 test model（物件圖）
	- Generic web model : 描述網站構成
		- Page：靜態（HTML）、Server Page（JSP）
		- Form：表單，有多個 Field
		- Frame：框架頁，包含其他 page
		- Llink：Page 間連結
	- 物件圖：每個類環城實際存在物件
		- ex. `index.html`, `login.jsp`,`index.html`指向`login.jsp`的 link
2. 靜態分析：不執行網站，分析物件圖與源碼
		- Unreachable page：BFS / DFS 走不到的 page
		- Broken link：檢查 link 目標page 是否存在
		- Form 欄位跟 bean 屬性不一致
```html
<form action="rigister.jsp">
	<input name="email">
	<input name="passwd"> <!-- Form field -->
</form>
```
```java
class UserBean {
	String email;
	String password; // bean 屬性，不一致
}
```
3. 針對 Test Model 每條路徑設計測試案例


### STLC : Software Testing in Life Cycle
![[Pasted image 20261212155818.png]]

#### Unit Testing
實作階段由**開發者**測試**自己寫的類別跟方法 (CUT**; Class / Code / Component Test) 
- **TDD（Test-Driven Development）**: 迫使工程師先理解需求寫出測試
	1. 從類別圖產生 `class` 骨架，每個 function 是空的會傳預設值
	2. 先選重要性高的功能寫測試
	3. 寫正式 Code 並測試，通過後針對 Code 重構 Refactoring
	4. 重複 2.~3.

#### Integration Testing
由**開發 / 測試人員**測試**元件介面互動行為的錯誤**，五種策略，驗收條件**依策略介面互動正確**

| Strategy                             | 做法               | 問題                                           |
| ------------------------------------ | ---------------- | -------------------------------------------- |
| Big bang                             | 一次全部測試           | 很難 Debug                                     |
| Top - down                           | 從呼叫點往下           | 需要 **stub**（模擬被呼叫的上層元件）<br>假設主程式 - 子程式結構，不適用 |
| Bottom - up                          | 從葉節點往上           | 需要 **Driver**（呼叫下層元件的程式）                     |
| Critical / <br>High - Priority First | 先整合關鍵元件，讓他們更常被測試 | Driver與 Stub 都要                              |
| Available Components First           | 元件好了就整合          | XP等敏捷方法採用                                    |

#### System Testing
測試團隊驗證系統滿足計劃中功能與非功能需求，驗收條件為高優先需求全部通過
-  Performance Testing: 測試系統的效率，評估系統吞吐量、回應時間、資源利用率等
-  Stress Testing: 測試系統扛不扛得住，評估系統超過負載數倍的承受能力
- Security Testing: 測試非預期行為，即攻擊者可利用的弱點
	- 白箱：用靜態分析找出易攻擊點，產生測試案例
	- 黑箱：用已知攻擊模式案例為惡意輸入
-  Recovery Testing: 可以讓軟體失效驗證系統是否正確


#### Acceptance Testing
使用者可以操作系統，用於向使用者證明系統滿足需求，驗收條件為使用者同意，處理回饋
- $\alpha$ Testing：使用者在**測試環境**下操作系統
- $\beta$ Testing：使用者在**生產環境**下操作系統

#### Regression Testing
開發與維運人員軟體或元件被修改後重新測試，驗收條件為測試全部通過
- 軟體能正常運作
- 修改沒有產生非預期副作用
- 重跑全部測試或只跑受修改影響的元件的測試子集