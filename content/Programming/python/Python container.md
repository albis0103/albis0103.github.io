##### List
```python
lst = ['a', 'b']

len(lst) # size()
lst.append(x) # add(x)
lst.insert(x, 0) # add(x, 0)
lst.pop()
lst.remove(x) # 刪第一個 x
lst.index(x) # indexOf
x in lst # contains
not lst # isEmtpy

for i, x in lst: # 同時要 index
lst[-1] # peek
lst[1:3] # 複製 [1, 3) = [1, 2]
lst.sort(key = lambda, reverse=True)
lst.count(x) # x 出現次數

```

##### Sort and Comparator
```python
sorted(arr, key = lambda s : s.score, reverse=True)
sorted(arr, key = lambda s : (-s.score, s.name)) # 多欄位比較
from functools import cmp_to_key # 需要 compare(a, b)
sorted(arr, key = cmp_to_key(lambda a, b: a.score - b.score))
```

#### 2-D matrix
```python
grid = [[0] *m for _ in range(n)]
```

#### Dict (HashMap)
```python
m = {}
m['a'] = 1 # put(a, 1)
m.get('a')
m.get('a', 0) # getOrDefault
m['a'] = m.get('a', 0) + 1 # merge
m.setdefault('a', 0) # putIfAbsent
m.pop('a')
len(m)

from collections import defaultdict
cnt = defaultdict(int); cnt['a'] += 1 # 預設 0
mapList = defaultdict(list); mapList[k].append(v)

for k, v in m.items(): # entrySet
	m.keys(); m.values();
	
for k, v in sorted(m.items()): # treeMap

```

#### Stack (直接用 list)
```python 
stk = []
stk.append(x) # push
stk.pop() # pop
stk[-1] # peek
not stk # isEmpty
```

#### LinkedList / Queue
```python
dq = deque()
dq.appendleft(x) # addFirst
dq.append(x) # addlast
dq.popleft(x) # removeLeft
dq.pop(x) # removeLast
dq[-1] # getLast
len(dq) # size
```


#### Min Heap
```python
import heapq

h = []
h = heapq.heapify(lst) # list to heap
h[0] # peek, min-value item
heapq.heappush(h, (priority, name)) # offer
heapq.heapppop(h) # poll

heapq.nlargest(k, lst); heapq.nsmallest(k, lst)

```