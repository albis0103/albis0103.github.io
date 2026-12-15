#### 問題
給定 $n$ 個物品，第 $i$  個物品重量 $w_i$ 、價值 $v_i$ ，背包容量 $W$ ，每個物品只能拿或不拿，求總重量不超過背包大小 $W$ 條件下，小偷總價值最大選取方式：
$$\max\sum_{i=1}^nv_ix_i\quad\sum_{i=1}^nw_ix_i≤W, \;x_i\in\{0, 1\}$$
#### 直覺 recursion

```python 
def dfs(i: int, chosen: set):
	if i == 0: 
		return value(chosen)
	if fits(chosen, i): # chosen weight + w_i ≤ W
		best = max(dfs(i-1, chosen), dfs(i-1, chosen | {i})
	else:
		best = dfs(i-1, chosen)
	return best
```
![[Pasted image 20261202141205.png]]
- `chosen` 在每條路徑都不同，cache 永遠不會命中

#### After Effect
- `(i, chosen)` ： 在 $i-1$ 建中挑一子集 $S$ 使得 $w(S)≤j$ （剩餘容量）且$\max v(S)$ 其中$j=W-\sum_{k\in\text{chosen}}w_k$ 
- 而這個問題**不需要詳細知道已選集合 `chosen` 內容，只需要知道剩餘容量$j$**，狀態從$(i, \text{chosen})$ 壓縮成 $(i, j)$
- 定義狀態$f(i, j)$ ：前 $i$ 個物件剩餘容量 $j$ 的最大價值$$f(i, j) = \max\left\{\sum_{k\in S}v(k),\; \sum_{k\in S}w_k≤j\right\}, \;S\in\{1,\dots,i\}$$
![[Pasted image 20261202144138.png]]
#### Optimal Substructure：推倒狀態轉移
$i^{th}$ 有兩種決定：
- 不拿：化為 $f(i-1, j)$
- 拿(需 $w_i≤j$)：獲得 $v_i$ ，問題化為 $f(i-1, j-w_i)$ 

#### Overlapping Subproblem
從 $(n, W)$ 展開，不同路徑可以到同個 $(i, j)$ 
- 例如 $w_2=w_3=3$ ，「不拿 2 拿 3」 跟 「不拿 3 拿 2」 到達同個 $(1 - j - 3)$
- $f(i, j)$只依賴 $f(i-1,j)$ 

#### 最終遞迴 (Top-Down)
```python
def dfs(i, j):
	if i == 0:
		return 0
	if w[i] > j:
		return f(i-1, j)
	return max(f(i-1, j), v[i] + f(i-1, j-w[i]))
```

##### Bottom up 填表
```python
f = [[0] * (W+1) for _ in range(n+1)]
for i in range(n+1):
	for j in range(W+1):
		f[i][j] = f[i-1][j]
		if w[i] <= j:
			f[i][j] = max(f[i-1][j], v[i] + f[i-1][j-w[i]])
```