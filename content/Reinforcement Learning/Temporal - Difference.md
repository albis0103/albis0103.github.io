

## 核心想法

TD 結合 MC（從實際經驗取樣、不需環境模型）與 DP（bootstrap：用現有估計更新現有估計）。它不等 episode 結束，每一步轉移 $(S_t,A_t,R_{t+1},S_{t+1})$ 之後就更新。

由 Bellman expectation equation：

$$V^\pi(s)=\mathbb{E}_\pi\big[R_{t+1}+\gamma V^\pi(S_{t+1})\mid S_t=s\big]$$

TD 以單一樣本 $R_{t+1}+\gamma V(S_{t+1})$ 取代右側期望，得到 **TD(0)** 更新：

$$V(S_t)\leftarrow V(S_t)+\alpha,\delta_t,\qquad \delta_t=R_{t+1}+\gamma V(S_{t+1})-V(S_t)$$

$\delta_t$ 稱為 **TD error**，$R_{t+1}+\gamma V(S_{t+1})$ 稱為 **TD target**。terminal state 的 $V=0$。

## 與 MC 的比較

| |更新目標|Bias|Variance|需 episode 結束|
|---|---|---|---|---|
|MC|$G_t$|無|高|是|
|TD(0)|$R_{t+1}+\gamma V(S_{t+1})$|有（目標含 $V$ 的誤差）|低（只含一步隨機性）|否|

- TD target 只涉及一步的隨機轉移與獎勵，所以變異數低。
- 目標中的 $V(S_{t+1})$ 本身是估計值，所以有偏。
- 收斂性：tabular 情況下，在適當的步長條件（Robbins–Monro）下 TD(0) 收斂到 $V^\pi$。
- 對有限資料反覆訓練時，batch TD(0) 收斂到最大似然 Markov 模型的 certainty-equivalence 估計，batch MC 則收斂到最小化訓練集上 MSE 的解。

## $n$-step TD 與 TD($\lambda$)

$n$-step return：

$$G_t^{(n)}=\sum_{k=0}^{n-1}\gamma^kR_{t+k+1}+\gamma^nV(S_{t+n})$$

$n=1$ 為 TD(0)，$n\to\infty$（到 episode 結束）為 MC。

$\lambda$-return 對各 $n$ 做幾何加權：

$$G_t^{\lambda}=(1-\lambda)\sum_{n=1}^{\infty}\lambda^{n-1}G_t^{(n)}$$

$\lambda=0$ 為 TD(0)，$\lambda=1$ 為 MC。後向視角使用 eligibility trace $e_t(s)=\gamma\lambda e_{t-1}(s)+\mathbb{1}{S_t=s}$，更新為 $V(s)\leftarrow V(s)+\alpha,\delta_t,e_t(s)$。

## TD Control

把 TD 用於動作價值 $Q$：

- **SARSA（on-policy）**：  
    $$Q(S_t,A_t)\leftarrow Q(S_t,A_t)+\alpha\big[R_{t+1}+\gamma Q(S_{t+1},A_{t+1})-Q(S_t,A_t)\big]$$  
    $A_{t+1}$ 由當前行為策略（如 $\varepsilon$-greedy）抽出。
- **Q-learning（off-policy）**：  
    $$Q(S_t,A_t)\leftarrow Q(S_t,A_t)+\alpha\big[R_{t+1}+\gamma\max_{a'}Q(S_{t+1},a')-Q(S_t,A_t)\big]$$  
    目標對應 $Q^*$ 的 Bellman optimality equation，與行為策略無關，不需要 importance sampling。
- **Expected SARSA**：用 $\sum_{a'}\pi(a'\mid S_{t+1})Q(S_{t+1},a')$ 取代取樣的 $Q(S_{t+1},A_{t+1})$，進一步降低變異數。

## Function Approximation 下的 TD

以 $\hat v(s;\mathbf{w})$ 近似 $V$，使用 semi-gradient 更新：

$$\mathbf{w}\leftarrow\mathbf{w}+\alpha,\delta_t,\nabla_{\mathbf{w}}\hat v(S_t;\mathbf{w})$$

稱為 semi-gradient 是因為 TD target 中的 $\hat v(S_{t+1};\mathbf{w})$ 被視為常數、不對 $\mathbf{w}$ 微分。on-policy 線性情況下收斂（到 TD fixed point）。**Deadly triad**（function approximation + bootstrapping + off-policy）可能導致發散，這是 DQN 引入 target network 與 experience replay 的動機。

## 在 Actor-Critic 中的用途

critic 以 TD 學習 $V_\phi$，TD error 作為 advantage 的樣本估計：

$$\delta_t=R_{t+1}+\gamma V_\phi(S_{t+1})-V_\phi(S_t)\approx A^\pi(S_t,A_t)$$

因為 $\mathbb{E}[\delta_t\mid S_t,A_t]=A^\pi(S_t,A_t)$（當 $V_\phi=V^\pi$ 時），可取代 REINFORCE 中的 $G_t$，以引入少量偏差換取大幅降低的變異數。GAE 即是對 $\delta_t$ 做 $\lambda$ 加權和：$\hat A_t^{\text{GAE}(\gamma,\lambda)}=\sum_{l\ge0}(\gamma\lambda)^l\delta_{t+l}$。

需要的話，我可以接著推導 TD(0) 的收斂性，或 Q-learning 與 SARSA 在 cliff-walking 上的行為差異。