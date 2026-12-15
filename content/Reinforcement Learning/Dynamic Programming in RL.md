在已知 MDP 完整 model  $p(s|s',a)$ 下, 用 [[Bellman Equation]] 做 Iteration 求出最佳價值函數跟策略。
1. **Policy Evaluation**：目標是求給定 policy $\pi$ 的 $v_{\pi}$ ，對 [[Bellman Equation]] 做 Iteration$$v_{k+1} = \sum_{a\in\mathcal{A}}\pi(a|s)\sum_{s'\in\mathcal{S}}p(s|s', a)\left[r+\gamma v_k(s')\right]$$
	- 
2. Policy Improvement：對 $v_{\pi}$ 取 Greedy$$\pi'(s)=\arg\max_a\sum_{s',r}p(s',r|s,a)\left[r+\gamma v_{\pi}(s)\right]$$
	- by Policy Improvement Theorem, $v_{\pi'}(s)≥v_{\pi}(s)$對所有 $s$ 成立
3. Policy Iteration：交替做Evaluation 跟 Improvement$$\pi_0\rightarrow v_{\pi_0}\rightarrow\pi_1\rightarrow v_{\pi_1}\rightarrow \cdots \rightarrow \pi^*$$
	- In [[Finite Markov Decision Process]] 決策數量有限，在有限步數收斂到 $\pi^*$
4. Value Iteration：只做一次 sweep (完整掃描)，透過 greedy 不用做完完整 Evaluation （最佳子結構）$$v_{k+1}(s) = \max_a\sum_{s',r}p(s',r|s,a)[r + \gamma v_k(s')]$$

