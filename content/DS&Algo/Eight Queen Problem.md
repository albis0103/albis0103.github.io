在 8×8 棋盤擺放 8 個皇后，使任兩皇后不在同一列、同一行或同一斜線

#### Backtracking
- 每次處理第 $r$ 列（$r=0,\cdots,7$ ）
- Punch: 檢查目標行 `col`, 主對角線 ($r-c$相同), 副對角線($r+c$ 相同)是否合法
- Recursion: 
	- 合法放 Queen 進入 $r+1$ ，走到底 $r=8$ 紀錄、終止弟回
	- 非法回上個 $r-1$ 

```python
def solve_n_queens(n: int = 8) -> list[list[str]]:
	solutions = []
	cols = set()
	diag1, diag2 = set(), set() # 對角線
	board = [["."] * n for _ in range(n)]
	
	def backtrack(r: int):
		if r == n: # recursion 終止
			solutions.append([r.copy() for r in board])
			return
		for col in range(n):
			if col in cols or (r - col) in diag1 or (r + col) in diag2:
				continue # punch
			
			cols.add(col)
			diag1.add(r - col)
			diag2.add(r + col)
			board[r][col] = "Q" # 選擇
			
			backtrack(r + 1) # recursion
			
			# 撤銷
			board[r][col] = "."
			cols.remove(col)
			diag1.remove(r - col)
			diag2.remove(r + col)
			
			
			
```