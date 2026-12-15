### List Search
note: 
- array is **homogeneous** , elements are related by position
- record is **heterogeneous**, no relation between key and element
#### Sequential Search
##### 基本: 回報兩件事
- 有沒有找到？
- 在哪個 index？
```algo
seqSearch(
	var list <array>,
	var last <index>, // n
	var target <keyType>,
	ref locn, #output parameter found idx
)
{
	looker = 0;
	loop(looker < last && list[looker] != target)
		looker++;
	locn = looker
	if (target == list[looker])
		return true;
	else
		return false;
}
```

##### 變體
- **Sentinel**：透過在 array `last`後面放一個 taget 作為 sentinel 讓迴圈只剩一條件（`list[looker] != target`）
	- **Knuth (fewer boundary checks): Inner loop 有多個條件時，要縮減為一個條件**
- **Probability**：每次找到就把元素往前移一格，讓 list 依 搜尋機率排序
	- when elements founded, **swap with previous element**
- **Ordered list**：已經排序的 list 不用搜到結尾，在 `target > list[looker]` 會停止
	- **stop as soon as target ≤ current**

#### Binary Search
- List must be sorted
- Stop when target founded or first > last

```algo
bianrySearch(
	var list<array>, 
	var end<index>, 
	var target<keyType>, 
	ref locn<index>
)
{
	first = 0, last = end;
	loop(first <= last)
		mid = (first + last) / 2;
		if (target > list[mid])
			first = mid + 1;
		else if (target < list[mid])
			last = mid - 1;
		else
			// founded 強制離開
	locn = mid;
	if (target == list[mid])
		return true;
	else
		return false;
}
```
#### Hash List Search
- 目標：**一次就找到資料**，透過 Hashing algorithm 把 key 轉 address
- Collision 發生，透過 **Collision resolution** 把後來資料放到別的位置
- **Search, Insert 用相同** Hashing algorithm 查 home address，沒有就用 Collision resolution algorithm 決定下個位置
#### 重點名詞
- **Synonyms**: hash 到 同個 key的 資料集合
	- The set of keys that hash to same address.
- **Collision**：hashing address 已被佔用的現象
	- Occur when the computed address is already occupied（佔領）
- **Home address**：Hashing 產生的 address
- **Prime area**：包含所有 home address 的記憶體空間
- 

Hashing Methods

| Method                | 作法                                                       | 特性                                                                      |
| --------------------- | -------------------------------------------------------- | ----------------------------------------------------------------------- |
| **Direct**            | `key` 就是 `address`                                       | no synonym, no collision<br>but needs a slot for every possible key     |
| **Subtraction**       | `key` - 固定值                                              | 適用 `key` 連續但不從 1 開始<br>ex. 1001 ~ 1100 - 1000                           |
| **Modulo - Division** | `key` % `listSize`                                       | use remainder(余) not quotient(商)<br>ListSize 質數 (Prime) collision 較少    |
| **Digit extraction**  | 取中間特定位數                                                  | Digit Analysis 分析位數                                                     |
| **Midsquare**         | $($ `key`$)^2$ 取中間位數                                     | 會限制 `key` 大小                                                            |
| **Folding**           | `key`切成跟`addr`等長的 Fold <br>折疊後相加                         | 分為位移折疊 (Fold shift) 跟 邊界折疊 (Fold boundary)                              |
| **Rotation**          | 選轉最後一位到第一位                                               | ex. 600101 $\rightarrow$ 160010<br>Usually combined with another method |
| **Pseudorandom**      | `key` 當 $x$ 丟進亂數產生器 $f(x)$ ，`addr` = $f(x) \%$`listSize` | $f(x) = ax + b$,<br>$a,b$ 通常取質數                                         |
#### Floding shift v.s. Boundary
- Shift adds the segments as they are.
- Boundary reverses the outer segments（外層） before adding

ex. Using Fold - Boundary method and folding two digits at time and then modulo division of folded sum. If collision occur, using linear probing to resolve.
Store the key s shown in array with 19 elements. How many collisions occurred? what is the density of list after all key?
item : 224562, 137465, 214562, 140145, 214576, 162145, 144467, 199645, 234534
Ans: 
$$H(key) = \text{floded addr} \% 19$$
$$\begin{bmatrix}\text{0:}\\\text{1:140145, 234534 (move 2)}\\\text{2:234534}\\\text{3:199645}\\\text{4:144467}\\ \text{5:}\\\text{6:}\\\text{7:2145667}\\\text{8:162145}\\\text{9:}\\\text{10:}\\\text{11:}\\\text{12:}\\\text{13:137456}\\\text{14:214567}\\\text{15:}\\\text{16:}\\\text{17:224562}\\\text{18:}\end{bmatrix}$$
$$dentity = \frac{9}{19} \cdot 100$$

##### Clustering
資料在 hash list 堆積
- Primary Clustering：資料圍繞 **home address** 
- Secondary Clustering：資料沿著 **collision path** 聚集（即 collision 後探測的位置皆相同）

##### Collision Resolution

##### Three concept
- **Load Factor (or Density)**: $\alpha = \frac{k}{n}\cdot 100$ 
- **Number of elements examined** for stored data place must be **limited**
- **Clustering** : 資料在 hash list 堆積
	- Primary Clustering：資料圍繞 home address
	- Secondary Clustering：資料沿著 **collision path** 聚集（即 collision 後探測的位置皆相同）
- **Open addressing** ：只會在 Prime Area 內處理
	- Weakness : Each collision resolution increases the chance of future collision.

| 方法             | 作法                                                                                                | 特性                                                   |
| -------------- | ------------------------------------------------------------------------------------------------- | ---------------------------------------------------- |
| Linear probe   | `addr += 1`                                                                                       | 有 Primary Clustering                                 |
| Quadratic prob | `addr += `$(\text{碰撞次數})^2$                                                                       | 有 Secondary Clustering<br>Other location never probe |
| PseudoRandom   | `addr`$=(a\cdot \text{addr}+b) \% n$                                                              | 有 Secondary Clustering                               |
| Key offset     | `addr = `$h_1(\text{key}) + i\cdot h_2(\text{key})\%n$ <br>`offset`$=\lfloor\frac{key}{n}\rfloor$ |                                                      |

- Linked lists hashing ：即 chaining,
	- 解決每次 collision 增加未來 collision 機率問題
	- `Bucket` 內存 `pointer`指向 link list![[Pasted image 20261031214623.png|522]]
- Buckets
	- 一個 `bucket`內存 多個 `slot`, 可以存多個資料
	- overflow 有一樣問題![[Pasted image 20261031214652.png|490]]
