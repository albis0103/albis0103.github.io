
### Pseudocode
##### 定義
- Part of english, Part structured code
	- 三種 construction: sequence, selection, Iteration(loop)
		- Sequence : Statements **do not alter the execution path** within algorithm
		- Selection : **Evaluate one or more alternatives**
		- Loop : **iterates** block of code
- Data type: ex. `data <dataType>`, `link <pointer to node>`
- **Algorithm Header** : name, parameter, `Pre`, `Post`, `Return`
	- Parameter 有 `val`(pass by value), `ref` (pass by reference)
	- `Pre`：參數要求，每隔參數都要寫
		- Is condition on parameter before execution
	- `Post`：已執行動作跟 output parameter 的狀態
- **Output Parameter v.s. Return value**
	- output parameter 以 `ref` 傳入，表示經過 Algorithm 除了 Return value 想表達的輸出狀態 
		- ex. Search的 `locn` 是 output parameter, `found <Boolean>` 是 return value
	- 變數命名：要有意義，不要用 single character name, generic name

#### ADT (Abstract Data Type)

- 演進： 
	1. spaghetti code (非結構、線性 program) 
	2. Modular Programming (Function oriented)
	3. 結構化程式設計
	4. Object - oriented
- Data type: a **set of Data** and **operations** can be perform on data
- Atomic data: 單一不可分割的實體（integer, float, point, character）
	- Atomic data type : 一組值（values）＋一組運算（operations）
- Composite data：atomic 相反，多實體組合（ex. 電話 = 區號 + ...）
- **Data Structure**
	- 多個 data type 或 data structure(composite data) 的組合
	- 表示這些元素之間的關係（結構）
- **ADT 只關心 能做什麼（what）不關心怎麼做（how）**
- user only sees the **operation names and parameters.**
	- Declaration of data
	- Declaration of operations
	- Encapsulation of data and operations
- Abstraction: 只說明能做什麼（what），隱藏實做細節

#### Time Complexity
##### Big - O
set every coefficient to 1, **keep the largest term** and drop the rest

$$O(1)<O(\log n)< O(n)<O(\log n!)<O(n^2)<O(1.001^n)<O(n!)<2^{2^n}$$
Outer iteration x inner iterations.
```algo
for i = 1 to n
	for j = 1 to i
		...
```
ans

| i   | 1   | 2   | ... | n    |
| --- | --- | --- | --- | ---- |
| j   | 1   | 1,2 | ... | 1..n |
$$1+2+\cdots+n = \frac{(1+n)n}{2}=O(n^2)$$
note: 
- Matrix addition : $O(n^2)$
- Matrix Multiplication : $O(n^3)$
