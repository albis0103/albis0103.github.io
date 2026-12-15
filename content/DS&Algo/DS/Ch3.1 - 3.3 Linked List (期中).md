
|             | Create, Search      | Insert, Delete |
| ----------- | ------------------- | -------------- |
| Array       | good, search $O(1)$ | bad $O(n)$     |
| Linked list | bad , search $O(n)$ | good $O(1)$    |
![[Pasted image 20261031220918.png]]
- General Linked list
	- 可以 `Insert` , `Delete` anywhere, 沒有限制
	- ex. Random (Unordered) list, Ordered list
- Restricted
	- 只能在兩端 `Insert`, `Delete` at the ends
	- ex. `Queue` FIFO, `Stack` LIFO
	- **Traversal not applicable to restricted lists**

#### Data Structure
- **Head Structure**：`pHead` + `count`（視情況 + `pos`, `rear`）
```algo
list{
	head <pointer>
	count <integer>
}
```
- **Node**：`data` + `link`
	- Single link list 每個 Node 只會被 predecessor 的一個 link 指向
	- **Self-referential structure**：每個 instance 有 pointer **指向同結構型別的instance**
```algo
node{
	data <dataType>
	link <pointer>
}
```
- **pointer:** 
	- `pLoc`：指向目前操作存取 node（currently being accessed）
	- `pPre`：指向前一個 node（points to `pLoc`predecessor）
	- `pLast`（`pRear`）：指向最後一個node，非必要，方便 programming
		- used for Rear Insertion $O(1)$, but Rear Deletion still $O(n)$ 
	- `pNew`：指向新配置 node
- Empty Linked list：只有一個 `pHead -> null`
#### Insertion
1. allocate memory and store data
2. point the new node to its successor
3. point the predecessor to new node

- Memory overflow : `insertNode` just return false. The calling module decides how handle it.
##### Insert Node
- **empty** or **Beginning** case
![[Pasted image 20261102200039.png|406]]
- **middle** or **End** case
	- Inserting at the end and in middle use same code
![[Pasted image 20261102200408.png|386]]


```algo
insertNode(
	ref list <metadata>,
	val pPre <pointer>,
	val data <dataType>
	)
{
	allocate(pNew);
	if (memory overflow)
		return false;
	
	if (pPre == null) // 1. empty or beginning case
		pNew -> link = list.head;
		list.head = pNew;
	else // 2. middle or end case
		pNew -> link = pPre -> link;
		pPre -> link = pNew;
		
	list.count++;
	return true;
		
}
```

#### Deletion
##### Delete Node
- Delete first node or empty case![[Pasted image 20261102201048.png|490]]
- Delete node general case(delete node before `pPre`)![[Pasted image 20261102201106.png|490]]

```algo
deleteNode(
	ref list <metadata>,
	val pPre <pointer>, 
	val pLoc <pointer>,
	ref data <dataType>
)
{
	data = pLoc -> data;
	if (pPre == null) // first or emptry case
		list.head = null;
	else // middle case
		pPre -> link = pLoc -> link;
	list.count--;
	free(pLoc);
	return
}

```


#### Retrival
##### Search List ( in ordered - list)
- Result : 
	- `pLoc` is first node with key $≥$ target
	- `pPre` is largest node with key $<$ target

```algo
searchList(
	val list <metadata>,
	ref pPre <pointer>,
	ref pLoc <pointer>,
	val target <keyType>
)
{
	pPre = null, pLoc = list.head;
	
	loop(pLoc != null && target > ploc -> data)
		pPre = pLoc;
		pLoc = pLoc -> link;
	if (pLoc = null) // empty case
		return false;
	else
		if (target == pLoc -> data.key)
			return true;
		else
			return false;
}
```

| condition                                  | pPre                                        | pLoc                | return |
| ------------------------------------------ | ------------------------------------------- | ------------------- | ------ |
| Target < **first**                         | null                                        | first               | false  |
| Target = **first**                         | null                                        | first               | true   |
| first < target < last<br>(in - **middle**) | Largest node < target<br>(`pLoc` predessor) | first node > target | false  |
| target equal **middle**                    | node predecessor                            | equal node          | true   |
| target = **last**                          | last predecessor                            | last                | true   |
| target > **last**                          | last                                        | null                | false  |

#### Traversal
##### Traverse List
```algo
pWalker = list.head;
loop (pWalker != null)
	process(pWalker -> data);
	pWalker = pWalker -> link;
```

##### getNext
- `pPos`：need to remember where we are
- `fromWhere`：'0'（`false`）start from first node，'1'（`true`）continue from `pPos`（差別在`pPos = ?`）
```algo
getNext(
	ref list <metadata>,
	val froWhere <boolean>,
	ref dataOut <dataType>
)
{
	if (fromWhere = 0) // start from first
		if (list.count = 0)	
			success = false;
		else
			list.pos = list.head;
			dataOut = list.pos -> data;
			success = true;
	else // continue from pos
		if (list.pos -> link == null)
			success = false;
		else
			list.pos = list.pos -> link;
			dataOut = list.pos -> data;
			success = true;
	return success;
}
```

##### destroyList
- `dltPtr`：指向即將刪除的一些 nodes

```algo
destroylist(ref pList <metadata>)
{
	loop(list.count != 0)
		dltPtr = list.head;
		list.head = dltPtr -> link // or list.head = list.head.next
		list.count--;
	list.pos = null;
	return
}
```
