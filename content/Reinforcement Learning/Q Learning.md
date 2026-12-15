是一種 **model-free, off-policy, value-based** 的 TD (Temporal-Difference) 強化學習演算法。在不知道環境轉移機率 $p(s'|s,a)$ 與 獎勵函數 $R$ 下，從互動樣本 $(s, a, r, s')$ 學習最佳動作價值函數 $Q^*(s, a)$ 
$$\pi^*(s)=\arg\max_aQ^*(s,a)$$
#### 形式
環境Model 為 MDP $(\mathcal{S}, \mathcal{A}, P, R, \gamma))$ 
##### 動作價值函數
$$Q^*(s,a)=\mathbb E _{\pi}\left[\sum_{k=0}^{\infty}\gamma^kr_{t+k+1} | s_t=s, a+t=a\right]$$
最佳動作價值函數滿足 Bellman Optimality Equation：
$$Q^*(s,a)=\mathbb E_{s'\sim P(\cdot|s,a)}\left[r+\gamma\max_{a'}Q^*(s', a')\right]$$

#### 更新規則
每觀察到一筆轉移 $(s_t, a_t, r_{t+1}, s_{t+1})$，更新：

$$Q(s_t,a_t) \leftarrow Q(s_t,a_t) + \alpha\left[\underbrace{r_{t+1} + \gamma \max_{a'} Q(s_{t+1},a')}_{\text{TD target}} - Q(s_t,a_t)\right]$$

- $α ∈ (0,1]$：學習率
- 括號內為 **TD error** δ_t，即目標值與當前估計的差
- TD target 使用 bootstrapping：以現有的 Q 估計值取代完整回報

#### Tabular Q-learning
1. **Q-table**: $|\mathcal{S}| \times |\mathcal{A}|$ 的 table 儲存 $Q(s,a)$

| state \ action        | $a_1$         | $a_2$         | ... | $a_{\|\mathcal{A}\|}$ |
| --------------------- | ------------- | ------------- | --- | --------------------- |
| $s_1$                 | $Q(s_1, a_1)$ | $Q(s_1, a_2)$ | ... |                       |
| $s_2$                 |               |               |     |                       |
| ...                   |               |               |     |                       |
| $s_{\|\mathcal{S}\|}$ |               |               |     |                       |
- 每一格是獨立估計值，初始值 $0$ 
- 終止狀態整列固定 $0$ ，TD target 只剩 $r$ 
- 每次更新只修改 $(s,a)$ 那格，其他格不變
- 取 policy：每列的 policy $\pi(s) = \arg\max_a Q(s,a)$ 
- 選 action：$\epsilon$ - greedy 讀取 $s$ 那一列 選 action

2. 更新
	1. 在當前 $s$ ，依 $\epsilon$ - greedy 選 $a$ 
	2. 執行 $a$  觀察 $r$ 跟 $s'$ 
	3. 讀 $s'$ 那列取 $\max_{a'}Q(s',a')$ $$Q(s,a)\leftarrow Q(s,a) + \alpha \left[r + \gamma\max_aQ(s',a') - Q(s,a)\right]$$

