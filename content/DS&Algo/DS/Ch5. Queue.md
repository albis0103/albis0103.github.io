### 基本觀念
- **FIFO**: Data 只能從 `rear`插入、`front`刪除
- 與 stack 差異：Queue 要追蹤 `front` 跟 `rear` 兩端，stack 只管 `top` 一端


| 運算          | 說明                      | 異常        |
| ----------- | ----------------------- | --------- |
| Enqueue     | 在 `rear` 插入，新元素成為`rear` | Overflow  |
| Dequeue     | 從 `front`刪除並回傳          | Underflow |
| Queue front | 回傳 `front`資料            |           |
| Queue rear  | 回傳 `rear`資料             |           |
#### Linked List Implement
- Header: `front`, `rear`, `count`
- Data: `data`, `next`
![[Pasted image 20261210000556.png]]

#### Create Queue
```algo
createQueue( ref queue <metadata>)
{
	queue.front = null;
	queue.rear = null;
	queue.count = 0;
}
```

#### Enqueue
2 Case: Empty or With data queue
```algo
enqueue (
	ref queue <metadata>,
	val dataIn <dataType>
)
{
	if (queue full)
		return false
	allocate(newPtr)
	newPtr -> data = dataIn;
	newPtr -> link = null;
	if (queue.count == 0) // case: empty queue
		queue.front = newPtr;
	else // case: queue with data
		newPtr -> link = queue.rear;
	queue.rear = newPtr;
	queue.count++;
	return True;
}
```

#### Dequeue
2 Cases: delete only one item in queue or delete front item in queue
```algo
dequeue (
	ref queue <metadata>,
	ref item <dataType>
)
{
	if (queue.count == 0)
		return false // underflow
		
	item = queue.front -> data;
	delPtr = queue.front
	if (queue.count == 0)
		queue.rear = null;
	queue.front = queue.front -> next;
	queue.count--;
	recycle(delPtr);
	return True;
}
```

#### Queue front, rear, isEmpty
```algo
queueFront(queue, dataOut) {
	if (queue.count == 0) return false;
	else
		dataOut = queue.front;
		return True;
}

queueRear(queue, dataOut) {
	if (queue.count == 0) return false;
	else
		dataOut = queue.rear;
		return True;
}
queueEmpty(queue) { return queue.count == 0}
```

#### Destroy Queue
```algo
destroyQueue(queue)
{
	pWalker = queue.front;
	loop (pWalker not null)
		delPtr = pWalker;
		pWalker = pWalker -> next;
		recycle(delPtr);
	queue.front = null;
	queue.rear = null;
	queue.count = 0;
	return
}
```


#### Queueing Theory
[[Queuing Theory]]
- 定義：應用數學一個領域，用來預測 queue 效能。分為 single-server 與 multi-server
- Customer: 需要服務的人，Service：完成需求的活動
- 影響 Queue 的兩大因素
	- Arrival rate  $\lambda$（可隨機或規律）
		- poisson 到達下，間隔 $T_a \sim \mathrm{Exp}(\lambda)$，$E[T_a]=1/\lambda$。也可以是規律的：$T_a = 1/\lambda$ 為常數。
	- Service Time $S$ ：完成一筆請求平均處理時間
- 兩因素組合，即使用率 $\rho$ $$\rho = \lambda\,E[S] = \frac{\lambda}{\mu}, \qquad \text{多伺服器：}\ \rho = \frac{\lambda}{c\mu}$$
- 到達越快、service time 越長，queue 越長（$\rho$ 遞增）$$L_q = \frac{\rho^2}{1-\rho}, \qquad \frac{dL_q}{d\rho} = \frac{\rho(2-\rho)}{(1-\rho)^2} > 0 \quad (0<\rho<1)$$
- 理想情況是到達綠與 Service Time 相符$$\rho = \frac{\lambda}{\mu} < 1 \quad(\text{穩定條件}), \qquad \text{且 } \rho \rightarrow1 \text{（高使用率）}$$

	- $\rho = 1$ 本身是穩定性的邊界，此時 $W_q \to \infty$。
- **預測目標：最小化閒置 server 與等待的顧客**
	- 伺服器閒置的比例：$p_0 = 1-\rho$
	- 顧客的平均等待時間：$W_q = \dfrac{\rho}{\mu-\lambda}$
	- Idle 比例隨 $\rho$ 遞減，平均等待時間隨 $\rho$ 遞增，所以要在兩者之間取捨。
- **可預測 queue time、平均 queue 大小、最大 queue 大小**

	- Queue time：$W_q = \dfrac{\rho}{\mu-\lambda}$
	- 平均 queue 大小：$L_q = \dfrac{\rho^2}{1-\rho}$
	- 最大 queue 大小：無限容量下沒有確定上界，只能用尾端機率 $P(N>k)=\rho^{k+1}$ 表示。給定可接受的溢出機率 $\varepsilon$，所需的容量 $k$ 滿足：$$\rho^{k+1} \le \varepsilon \;\Rightarrow\; k \ge \frac{\ln \varepsilon}{\ln \rho} - 1$$
- **Response time**： 是顧客進入 queue 到離開 server 的平均時間：$$W = W_q + E[S] = W_q + \frac{1}{\mu}$$
	- M/M/1 下 $W = \dfrac{1}{\mu-\lambda}$，並且與 $L$ 滿足 Little 定律 $L=\lambda W$。

#### Queue Simulation（taffy store）

- 目的：產生 queue 效能統計。模擬一天 = **480 分鐘**（8 小時 × 60），時鐘每次前進 1 分鐘。
- **每一分鐘檢查三個事件**：
    - **New customer**：亂數 1–4，等於 **4** 才有顧客到達（平均每 4 分鐘一位）。
    - **Server free**：server 閒置時，才開始服務 queue 中等待的下一位顧客。
    - **Service complete**：該顧客處理完成時，收集統計並把 server 設為閒置。
- **結束時間 = start time + service time − 1**。
- 需要四種資料結構：queue head、queue node、current customer status、simulation statistics。
    - 每位顧客記錄：customer number、arrival time、start time、service time。
    - `simStats`：服務的顧客總數、service time 的總和與平均、wait time 的總和與平均、queue 中同時的最大顧客數。
- 設計：一個 driver 模組呼叫三個處理模組（newCustomer、serverFree、svcComplete），結束時 printStats。
- 迴圈結束條件（旗標 `moreCusts`）：**已跑完分配的時間**，**且** queue 中沒有等待的顧客。

#### Categorizing Data

- 不破壞資料原本順序的前提下分組，結果**不是排序，而是依規則分類**。範例：<10、10–19、20–29、≥30 共四組。
- 做法：每個類別建一個 queue，用 multiway selection（`elseif`）決定放進哪個 queue，全部處理完再印出各 queue。