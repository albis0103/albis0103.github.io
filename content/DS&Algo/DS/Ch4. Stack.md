#### 基本觀念
- Stack 是 Linear list, 增刪只在一端(top) ，**LIFO**
- 三個基本運算

| 運算        | 說明           | 異常狀態                |
| --------- | ------------ | ------------------- |
| Push      | 在 Top 加入資料   | Overflow（空間不夠）      |
| Pop       | 移除 Top 資料並回傳 | Underflow（Stack 為空） |
| Stack top | 回傳 top資料，不刪除 | Underflow（Stack 為空） |
#### Linked list Implement
![[Pasted image 20261205204135.png]]
- **Head**: `top` pointer + `count`
- **Data node**: `data` + `next`
- 8 operations: create, **push, pop, stack top**, empty, full, count, destroy
```algo
createStack(ref stack <metadata>)
{
	stack.count = 0
	stack.top = null
	return
}
```
##### Push Stack
1. Find memory
2. Assign data
3. **先** set `next` pointer
4. **再** update stack `top` pointer
5. stack `count` add 1
```algo
pushStack(
	ref stack <metadata>,
	val data <dataType>,
)
{
if (stack full) // overflow
	success = false
else
	allocate(newPtr)
	newPtr -> data = data
	newPtr -> next = stack.top
	stack.top = newPtr
	stack.count++
	success = True
}
return True
```

##### Pop stack
```algo
popStack(
	ref stack <metadata>,
	ref dataOut <dataType>
)
{
	if (stack empty) // underflow
		success = false
	else
		delPtr = stack.top
		dataOut = delPtr -> data
		stack.top = stack.top -> next
		stack.count--
		recycle(delPtr)
		success = True
	return success
}
```

##### Stack Top
```algo
if (stack empty)
	success = false
else
	dataOut = stack.top -> data
	success = true
return success
```

**The calling program may not access to the stack head node.**
- `emptyStack`, `fullStack`, `stackCount` 都是 data hiding 實作，caller 不能直接存取 `head`
- `fullStack`：若 memory available 就回傳 false
```algo
// ex. caller 想知道是否 empty
if (stack.count == 0) // 不允許
if (emptyStack(stack)) // data hiding
```

#### Application (四種)

| Application                  | 重點                                                                                                                                                                       |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Reverse a list               | 輸入逐一` push`, 在全部 `pop` 輸出                                                                                                                                                |
| Decimal $\rightarrow$ Binary | 不斷 `push number % 2; number /= 2 `<br>`until number ≤ 0`                                                                                                                 |
| Parse Parenetheses           | 遇 open parentheses push; <br>遇 close parentheses : <br>若 stack empty $\rightarrow$ Error: close not match，否則不斷 `pop`<br>讀完 stack 不完空 $\rightarrow$ Error: open not match |
| Backtracking                 | goal seeking （每個決策點要記住位置才能撤回）<br>eight queens（下一列放不下就退回上個 queen 換下一欄）[[Eight Queen Problem]]                                                                             |


```algo
parseParens()
{
	loop (more data)
	{
		read(character);
		if (character is opening parenthesis) // '('
			pushStack(stack, character);
		else
			if (character is closing parenthesis) // ')'
				if (emptyStack(stack))
					print(Error: closing parenthesis not match);
				else
					popStack(stack, token)
	}
	if (not emptyStack(stack))
		print(Error: opening parenthesis not match);
}
```
**Infix $\rightarrow$ Postfix**
- `(` 直接 `push` ，`)` 一直 `pop` 直到`)`
- 遇到 **operator**: 優先權 > `top` $\rightarrow$ `push`，優先權 ≤ `top`一直 `pop` 直到優先權 > `top`在 `push`
- 遇到 **operand**：直接輸出
[[Infix to Postfix algo]]
##### HY 版
```algo
while ( Infrx 尚未 scan 玩)
{
	x = nextToken(infix);
	if (x is operand)
		print(x);
	else if (x is '(')
		push(x, s);
	else if (x is ')')
		repeat
			y = pop(s);
			if (y ≠ '(')
				print(x)
		until (y == ')')
		
	else
		switch (比較優先級(x, s.top)
			case x > s.top:
				push(s,x)
			case x ≤ s.top
				repeat
					y = pop(s)
					print(y)
				until (x > s.top)
				push(s, x);
	while (!s.isEmpty())
		y = pop(s);
		print(y);
}
```

##### Evaluating postfix
- 遇到 **operand** $\rightarrow$ `push` operand value
- 遇到 **operator** $\rightarrow$ `pop`出 operand2, operand 1, 計算 operand1 `operator` operand2, `push` 結果
- 最後 `pop` 為答案

#### Stack ADT: Array Implement
- 適用時機： Stack's maximum size can be calculated
- 比 linked list 更 efficient
- 結構：需要額外 metadata![[Pasted image 20261205234504.png]]