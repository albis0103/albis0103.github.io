
#### 與 bandit 差別
- 賭博機：$q_*(a), \forall \text{action }a$ 
- MDPs：
	- $q_*(a, s)$：每個 state $s$ 中，每個 action $a$ **估計**的 value
	- $v_*(s)$：給定最佳 action ，每個 state $s$ 的 value

[[Markov]]
### Agent - Environment Interface
每個 timestamp $t = 0, 1, 2, \cdots$ 
1. agent 觀察狀態 $S_t$ 
2. 選擇動作 $A_t \in \mathcal{A}(S_t)$ 
3. 環境回傳獎勵 $R_{t+1} \in \mathcal{R} \in \mathbb{R}$ 與 下個狀態 $S_{t+1}$ 
	-  $R(s, a, s')$ (or $R(s')$ ) also called **critic**, is **deterministic** 
反覆交錯得到一個序列:$$S_0, A_0, R_1, S_1, A_1, R_2, \cdots$$
![[Pasted image 20261105132854.png]]
#### Dynamic Function
In MDPs, $\mathcal{S}, \mathcal{A}, \mathcal{R}$ is finite set，對於隨機變數 $s'\in \mathcal{S}, r \in \mathcal{R}$ 的機率再給定先前的 state $s$ , action $a$ ，Transition Distribution
$$p(s',r | s,a)= P_r(S_t=s', R_t=r|S_{t-1}=s,A_{t-1}=a)$$
也就是$$\sum_{s'\in \mathcal{S}}\sum_{r\in \mathcal{R}}p(s',r|s,a)=1 \quad \forall s,a$$
可推導
- 狀態轉移概率：$p(s'|s,a) = \sum_r p(s',r|s,a)$
- 期望獎勵：$$r(s,a) = \mathbb{E}[R_{t+1}|s,a]=\sum_rr\sum_{s'}p(s',r|s,a)$$


##### Markov Property
下一步的分布只取決於當前的 $(S_t,A_t)$ 與更早歷史無關
$$P(S_{t+1},R_{t+1}|S_t,A_t)=P(S_{t+1},R_{t+1}|S_0,A_0,\cdots,S_t,A_t)$$

### Episodes and Returns
- Agent 目標要最大化**累積獎勵（Cumulative Reward）**$G$是 reward 的總和$$G_t \doteq R_{t+1}+R_{t+2}+\cdots+R_T$$
**Episodes Task**
- $T$ 最終 time stamp , 最終 Time stamp 有物理意義或條件觸發