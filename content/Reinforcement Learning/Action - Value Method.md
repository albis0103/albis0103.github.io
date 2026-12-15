
### Definition
Action - Value Method 是估計每個動作的價值，依估計值選動作的方法
-  Action $a$ 真實價值 $q_*(a)$：
$$  
q_*(a) \doteq \mathbb{E}[R_t \mid A_t = a]  $$
- 要維護估計值 $Q_t(a) \approx q_*(a)$ 
### 價值估計
#### Sample - average 方法
$$Q_t(a) = \frac{\sum_{i=1}^{t-1}R_i\cdot \mathbb{1}_{A_i=a}}{\sum_{i=1}^{t-1}\mathbb{1}_{A_i=a}}$$
依大樹法則，action $a$ 出現次數越多 ($N_t(a) \rightarrow \infty$)，$Q_t(a)$ 會收斂 $Q_t(a) \rightarrow q_*(a)$ 

#### Incremental Implement
前面描述將估計的 action - value 作為 Reward 的樣本均值，but 如何計算這些均值 $Q_t(a)$
$$Q_{n+1}=Q_n+\frac{1}{n}[R_n-Q_n]$$
- because: $Q_{n} = \frac{R_1+\cdots+R_{n-1}}{n-1}$
- 取平均（$\frac{1}{n}$）適用在 station 的問題

### Non Stationary Problem
Reward 如果會隨著變化，給固定的 step size $\alpha \in[0,1]$ 
$$Q_{n+1} = Q_n+\alpha[R_n-Q_n]$$ 
### 動作選擇

| 方法                        | 選擇規則                                                                                                                                                                                      | 特性                                         |
| ------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------ |
| Greedy                    | $A_t = \arg\max_a Q_t(a)$<br>                                                                                                                                                             | 純 exploitation，易卡在次優動作                     |
| ε-greedy                  | 機率 $1-\varepsilon$ 選 greedy，機率 $\varepsilon$ 均勻隨機選<br><br>$A_t \doteq \begin{cases} \arg\max_a Q_t(a) & \text{機率 } 1-\varepsilon \\ \text{均勻隨機選 } a & \text{機率 } \varepsilon \end{cases}$ | 所有動作的 $N_t(a)\to\infty$，保證收斂，但探索不區分動作的不確定性 |
| Optimistic initial values | 設 $Q_1(a)$ 高於真實值，搭配 greedy                                                                                                                                                                | 早期系統性探索，僅適用 stationary 問題                  |
| UCB                       | $A_t = \arg\max_a \left[Q_t(a) + c\sqrt{\dfrac{\ln t}{N_t(a)}}\right]$                                                                                                                    | 依不確定性探索；$N_t(a)$ 小的動作獲得較大 bonus            |
- $\epsilon$ - greedy 與 Optimistic - Initial - Values 都是要解決 greedy 卡死問題（第一回合選到的動作其 $Q_1$ 最高，不會 exploitation）
	- $\epsilon$  - greedy：隨機猜要不要 exploitaion
	- Optimistic Initial values：把初始值設成 $Q_1(A) = Q_1(B)=5$（高於任何可能的獎勵）：
		1. 選到 A，得 $R\approx 1$，$Q(A)$ 從 5 掉到約 4.6。
		2. 此時 $Q(B)=5 > Q(A)=4.6$，greedy 改選 B。
		3. B 被試過後也掉下來，兩者都往真實值收斂，最後 $Q(B)\to 3 > Q(A)\to 1$。
- USB (Upper Confidence Bound)：$Q_t(a)$ 只是$q_*(a)$ 的點估計，$a$ 樣本很少（$N_t(a)$ 很小）的時候誤差很大$$A_t = \arg\max_a \left[\underbrace{Q_t(a)}_{\text{exploitation}} + \underbrace{c\sqrt{\frac{\ln t}{N_t(a)}}}_{\text{exploration bonus}}\right]$$