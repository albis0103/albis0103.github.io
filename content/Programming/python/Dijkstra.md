
```python
def dijkstra():
	dist = [float('inf')] * n
	dist[s] = 0
	h = [(0, s)]
	while h :
		uDist, u = heapqpop(h)
		if uDist > dist[u]:
			continue
		for v, w in adj[u]:
			if d + w < dist[v]:
				dist[v] = d + w
				heapq.push(h, (dist[v], v))
		
```

