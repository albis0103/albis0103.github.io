![[Pasted image 20261209201116.png]]
- 整合程式 `buildLinkedList`: 
	1. `createList`進入 loop
	2. In - loop 依 menu 選操作
		- A: `addNode`（含`getNode`）
		- D: `removeNode`
		- P: `printList`
		- Q: Quit
	3. `destroyList`
##### addNode
- `SearchList` to located the insertion point, then `insertNode`
- Memory Overflow : 印 ERROR, abort
```algo
addNode(
	ref list <metadata>,
	val dataIn <dataType>
)
{
	found = searchList(list, pPre, pLoc, dataIn.key)
	if (found) // key already existed
		pirnt("ERROR: Data already in list");
	else
		success = insertNode(list, pPre, dataIn)
		if (not success)
			print("ERROR: Out of memory")
			abort algorigthm; 
	return
}
```

##### Remove Node
一樣先 `searchList`找node, 沒找到印 Error

##### Print List
- 第一次呼叫 traverse must have `Fromwhere` Flag fo 0
```algo
printList(val list <metadata>)
{
	if (emptyList(list))
		print("no data in list");
	else
		count = 0;
		moreData = getNext(list, 0, dataPtr);
		loop (moreData == True)
			count++;
			print(count, dataPtr)
			moredata = getNext(list, count, dataptr)
}
```
- 測試
	- Insert（4種）：空 list, First node 前、兩 node 之間、last Node 後
	- Delete（4種）：空 list、刪 First node、刪中間、刪 last

### List Applications
##### Append lists
![[Pasted image 20261209203934.png]]
```algo
append(
	ref list1 <metadata>,
	val list2 <metadata>
)
{
	if (list1.count == 0)
		list1.head = list2.head
	else
		pLoc = list1.head
		loop (pLoc -> link not null)
			pLoc = pLoc -> link
		pLoc -> link = list2.next
	list1.count = list1.count + list2.count;
	return
}
```
##### Array of lists
每條 linked list 代表二維 array 中的一列，node 表示各欄

### Complex Linked List Structure
#### Circularly Linked List
Header 多了`rear，最後一個 Node 的 `link`指向 First Node，插入或刪除 Last Node 要更新 Header 的 `rear`，並讓 Last Node `link`指向 First Node
![[Pasted image 20261209211809.png]]

| 優點                                   | 缺點                                         |
| ------------------------------------ | ------------------------------------------ |
| 可以從中間開始 Search, target 在 node 之前也會找到 | target 不存在會一直 loop<br><br>所以需要先存起點位置作為中斷條件 |
```algo
startAddress = list.pLoc;
loop (
	target ≠ pLoc->data.key 
	AND pLoc->link ≠ startAddress
)
```
#### Doubly Linked Lists
- 每個 Node 有兩個指標：`back`（Predecessor）跟`fore`(Successor)
- Header : `count`, `head`, `rear`（非必要）

##### Insertion
兩個case，要檢查 `pSucc`決定更改`rear`或`pSucc -> back`

| Null or Before first node            | Between two node                     |
| ------------------------------------ | ------------------------------------ |
| ![[Pasted image 20261209213501.png]] | ![[Pasted image 20261209213509.png]] |

```algo
insertDbl(
	ref list <metadata>,
	val dataIn <dataType>
){
	if (full list)
		return 0; // memory overflow
	found = searchList(list, pPre, pSucc, dataIn.key)
	if (not found)
		allocate(pNew)
		pNew -> data = dataIn
		if (pPre is null) // case: Null or First
			pNew -> back = null
			pNew -> fore = list.head // head is null
			list.head = pNew
		else // case: In middle
			pNew -> fore = pPre -> fore
			pNew -> back = pPre
			pPre -> fore = pNew
		if (pSucc == null)
			list.rear = pNew
		else
			pSucc -> back = pNew
		return 1
	return 2 // not found
}
```

##### Deletion
- 檢查 Predecessor，沒有改 `head`
- 檢查 Successor ，沒有改 `rear`
```algo
deleteDbl (
	ref list <metadata>,
	val pDlt <node ptr>
)
{
	if (pDlt null)
		Abort(Impossible condition)
		
	if (pDlt -> back not null) // check Predecessor
		pPred = pDlt -> back
		pPred -> fore = pDlt -> fore
	else
		list.head = pDlt -> fore
	
	if (pDlt -> fore not null) // check Successor
		pSucc = pDlt -> fore
		pSucc -> back = pDlt -> back
	else
		list.rear = pDlt -> back
	recycle(pDlt)
	return
}
```

#### Multi-linked Lists
同份資料有多組 `link` 順序。例如 Presidient 一組 `link`, spouse 一組 `link`
![[Pasted image 20261209221041.png]]
- 記憶體只配置一次，count只加一次，因為實體 `node`只有一個
