用於 MDP，計算最佳價值函數 $V^*(s)$ 跟 最佳 $Q$ 函數 $Q^*(s,a)$ ，找到最佳策略（policy,  $\pi^*(s_t) = a_t$ ）that $\max G$   
![[Pasted image 20261129212444.png]]
#### MDP
馬可夫決策過程$(\mathcal{S}, \mathcal{A}, p, \gamma)$
- 轉移機率：$p(s'|s,a)$
- 折扣因子：$\gamma \in [0,1)$
- 策略 policy：$\pi(a|s)$ 
- 回報（累積獎勵） Return : $G_t=R_{t+1}\gamma G_{t+1}=\sum_{k=0}^{\infty}\gamma^k R_{t+k+1}$ 
遞迴關係：$G_t=R_{t+1}+\gamma G_{t+1}$是 Bellmen Equation 來源，[[Finite Markov Decision Process]] 中 累積獎勵 (Return)
#### Bellman Value Function
- 價值函數 $V$
$$V^{\pi}(s)=\mathbb E_{\pi}\left[G|s_0=s\right]$$
- 可用 Bellman 寫成（$r = R(s,a,s')$）
$$V^{\pi}(s)=\mathbb E_{a \sim \pi \\ s' \sim P}\left[ r+\gamma V^{\pi}(s') \right]$$
$$V^{\pi}(s)=\sum_a\pi(a|s)\sum_{s'}p(s'|s,a)[r+\gamma V^{\pi}(s')]$$
- $Q$ 函數
$$Q^*(s,a)=\mathbb E_{\pi}\left[G|s_0=s,a_0=a\right]$$
- 可用 Bellman 寫成
$$Q^{\pi}(s,a)=\mathbb E_{ s' \sim P}\left[ r+\gamma\mathbb E_{a' \sim \pi } Q^{\pi}(s',a') \right]$$
$$Q^{\pi}(s,a)=\sum_{s'}p(s'|s,a)\left[r + \sum_a'\pi(a'|s')Q^{\pi}(s',a')\right]$$

兩者關係： 
$$V_{\pi}(s)=\sum_a \pi(a|s)Q^{\pi}(s,a)$$
$$V^*(s)=\max_aQ^*(s,a)$$

##### Optimal Bellman value function
（$r = R(s,a,s')$）
$$V^*(s)=\max_a\mathbb E_{s'\sim P}[r + \gamma V(s')]$$
可以寫成：（$r = R(s,a,s')$）
$$V^*(s)=\max_a\mathbb E_{s'\sim p}[r+\gamma \max_{a'}Q^*(s',a')]$$
$$Q^{*}(s,a)=\mathbb E_{s' \sim P}[r +\gamma \max_{a'}Q^{\pi}(s',a')]$$
可以寫成：
$$Q^*(s,a)=\mathbb{E}_{s'\sim P} \left[r + \gamma V^*(s')\right]$$
計算最佳價值 $V^*$ 跟最佳 $Q^*$ 是為了找到最佳策略
$$\pi^*(s)=\arg\max_aQ^*(s,a)$$
$r = R(s,a,s')$

| Policy  $a$ \ Env $s$                                | Deterministic Environment<br>確定性環境                       | Stochastic Environment<br>隨機性環境<br>$s' \sim P(s' \|s,a)$                              |
| ---------------------------------------------------- | -------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| **Deterministic Policy**<br>**確定性策略**                | $V^{\pi}(s)=r+\gamma V^{\pi}(s')$                        | $V^{\pi}(s)=\mathbb{E}_{s' \sim P}[r+\gamma V^{\pi}(s'$)                              |
| **Stochastic Policy<br>隨機性策略**<br>$a \sim \pi(a\|s)$ | $V^{\pi}(s)=\mathbb E_{a\sim \pi}[r+\gamma V^{\pi}(s')]$ | $$V^{\pi}(s)=\mathbb E_{a \sim \pi \\ s' \sim P}\left[ r+\gamma V^{\pi}(s') \right]$$ |





#### Bellmen Q Function


| Policy  $a$ \ Env $s$                                | Deterministic Environment<br>確定性環境                                   | Stochastic Environment<br>隨機性環境<br>$s' \sim P(s' \|s,a)$                                             |
| ---------------------------------------------------- | -------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| **Deterministic Policy**<br>**確定性策略**                | $Q^{\pi}(s,a)=r+\gamma Q(s',a')$                                     | $Q^{\pi}(s,a)=\mathbb E_{s' \sim P }[r + \gamma Q^{\pi}(s',a')]$                                     |
| **Stochastic Policy<br>隨機性策略**<br>$a \sim \pi(a\|s)$ | $Q^{\pi}(s,a) = r + \gamma \mathbb E_{a' \sim \pi}[Q^{\pi}(s', a')]$ | $$Q^{\pi}(s,a)=\mathbb E_{ s' \sim P}\left[ r+\gamma\mathbb E_{a \sim \pi } Q^{\pi}(s',a') \right]$$ |
