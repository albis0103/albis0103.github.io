: find the sequence that can trace successful$$\text{if }\exists \; e(u \rightarrow v) \text{ then u need to before v}$$  
	
- **Kahn's Algorithm**:
1. compute inDegree 
2. BFS enqueue, $\text{if inDegree } = 0$ 
```algo
G: Graph<V, E>;
inDegree[];
for v in G.V
	compute inDegree[v];
	
q = Queue()
q.enqueue(v) for all v : if inDegree[v] == 0
while(!q.isEmpty())
	u = q.dequeue();
	visited(u)
	for each v in G.adj[u]
		inDegree[v]--;
		if inDegree[v] == 0
			q.enqueue(v);
if nums of visited ≠ nums of Vertex
	return false;
```

	
- **DFS - based**:Run DFS, and will exists one path $u \rightarrow v$ that $u.finish > v.finish$ 