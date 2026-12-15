### Tree 基本

| 術語                    | 定義                                                                                                                                                                    |
| --------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Degree                | 與 node 相連 branch 數<br><br>Indegree：Branch is directed toward the node<br>Outdegree：Branch is directed away from the node<br>Degree = sum of indegree and outdegree    |
| Root                  | 第一個 node，Indegree = 0<br>Tree 至少有一個 node (root)，不可以為空<br><br>Each node must have indegree = 1, except root                                                            |
| Leaf                  | Outdegree = 0 的 Node                                                                                                                                                  |
| Internal Node         | 不是 root、leaf 的 Node                                                                                                                                                   |
| Parent / Child        | Parent: A node has successor nodes<br>Child: A node with a predecessor                                                                                                |
| Sibling               | nodes with same parent                                                                                                                                                |
| Ancestor / Descendant | Ancestor is Any node in path from root to the Node<br>Descendant is Any node in path below the parent node                                                            |
| Level                 | It's node distance from root<br>root at **level $0$**, sibling always at same level                                                                                   |
| Height                | Level of longest path leaf $+1$<br>some texts call depth                                                                                                              |
| Subtree               | subtree is connected structure below the root<br>recursive: tree may divided to subtree, subtrees can be subdivided in to subtree<br><br>**single node is a subtree** |

![[Pasted image 20261210112017.png]]
##### Tree Representation
- General Tree: 把樹狀結構畫出
- Parenthetical listing: 每個 `(`開始新的 Level，`)`結束回到上個 Level
	- ex. `A (B (C D) E F (G H I)`
### Binary Tree
每個 node `subTree` （left subtree, right subtree）不超過兩個，可以為空（`null tree`）
##### Height and Number of Nodes

| 項目                    | 數量                                       |
| --------------------- | ---------------------------------------- |
| Max Height            | $H_{max} = N$                            |
| min Height            | $H_{min} = \lfloor \log_2 N \rfloor + 1$ |
| Max numbers of  nodes | $2^h - 1$                                |
| min numbers of nodes  | $H$                                      |
| Balance factor        | $B = H_L - H_R$                          |
- Balanced: balence factor $B$ 為 $-1,0,1$ ，且 subtree 也 balanced
- Complete Tree (Full Tree): Tree  has maximum number of nodes for its height
- Nearly Complete Tree (Complete Tree): Has minimum height for its nodes and all nodes in last level are found on left
#### Traversal
每個 node 拜訪一次。分為 DFS: 先處理一個 child 下所有 Descendant 與 BFS: 一層處理完才下一層
- Depth-first 用 Stack (Recursive 本身用 Stack)
![[Pasted image 20261210124234.png|362]]

| Traversal | 順序  | example |
| --------- | --- | ------- |
| Preorder  | NLR | ABCDEF  |
| Inorder   | LNR | CBDAEF  |
| Postorder | LRN | CDBFEA  |
- Breadth-first：用queue
```algo
pointer = root
loop(pointer not null)
	process(pointer)
	if (pointer -> left) enqueue(pointer -> left)
	if (pointer -> right) enqueue(pointer -> right)
	if (not emptyQueue) pointer = dequeue()
	else pointer = null
return
```

#### Expression Tree
- 性質：`leaf` 是 operand, `root` 是 operator
- `inorder` $\rightarrow$ `infix`（輸出時要加`()`）, `preorder` $\rightarrow$ `prefix`, `postorder` $\rightarrow$  `postfix` 
#### General Tree to Binary Tree
第一個 child 變 left，下個sibling 變 right
1. 連接 sibling 
2. 刪除不用的 Branch （除了最左，連接 child 的 branch）

| Before                               | After                                |
| ------------------------------------ | ------------------------------------ |
| ![[Pasted image 20261210130508.png]] | ![[Pasted image 20261210130515.png]] |
#### General Tree Operation
##### Structure
用 **child - sibling** Implement
```algo
Struture Node {
	data <dataType>,
	firstChild <node pointer>,
	sibling <node pointer>,
}
```
##### Insertion
要指定 `parent`，三種方式
- **FIFO**: 插在 sibling list 的 rear（像 enqueue）
- **LIFO**：插在 sibling list 的 `front`
- Key - Sequenced：從 `parent -> firstChild` 沿著 `sibling`往下找到正確位置 then insert 
##### Deletion
只能刪 leaf, 若node 有 child 要先刪 child

### Huffman code
- 常見每個字元編碼方式都固定 bits 長度（ASCII: 7 bits, EBCDIC: 8 bits）
- Huffman code 讓 頻率高的字元 bit 較短，頻率低 bits 較長，常用於 data compression
##### steps
1. 所有字元一頻率排列 $\{\cdots,\text{低到高}\cdots,\}$ 
2. 取出權重最小（頻率最少）兩個 node 合成新 node 插入
3. 重複 2. 集合空