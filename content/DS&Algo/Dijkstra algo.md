```algo
Dijkstra(G<V,E>, W, s)
{
	init(G, s);
	selected = {}; // 已確定SPL的 node 集合
	PriQ = new PriorityQueue(G, v);
	
	while (!PriQ.isEmpty()){
		u = extract-min(PriQ); // 取最小d值的點 u
		add u to selected;
		for each v ∈ G.adj[u]
			relax(u, v, W);
	}
}

relax(u, v, W)
{
	if (v.d > u.d + W[u])
		v.d = u.d + W[u];
		v.π = u;
}
```