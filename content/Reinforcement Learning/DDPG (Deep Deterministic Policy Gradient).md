是 off-policy、model-free 的 actor-critic 演算法，用於**連續動作空間 $\mathcal{A}$** 

#### 問題設定
MDP $(\mathcal{S}, \mathcal{A}, P, r, \gamma)$ , $\mathcal{A} \in R^n$ 為連續空間，目標最大化期望折扣報酬：$$J(\theta)=\mathbb{E}_{s\sim\rho^{\mu}}\left[Q^{\mu}(s, \mu_{\theta}(s))\right]$$
連續空間 $\arg\max$不可行，用確定性策略 $a=\mu_{\theta}(s)$ 近似

#### 網路架構

| 元件                              | 功能                 |
| ------------------------------- | ------------------ |
| Actor $\mu_{\theta}(s)$         | 確定性策略，直接給動作        |
| Critic $Q_{\phi}(s,a)$          | 動作價值函數，評價 Actor 動作 |
| Target actor $\mu_{\theta'}(s)$ | 計算 TD target       |
| Target Critic $Q_{\phi'}(s,a)$  | 計算 TD target       |
#### 更新規則
**Critic**：最小化 TD error
$$y = r + \gamma Q_{\phi'}(s',\mu_{\theta'}(s'))\\L(\phi)=\mathbb{E}_{(s,a,r,s')\sim\mathcal{D}}\left[(Q_{\phi}(s,a) - y)^2\right]$$
**Actor**：deterministic policy gradient 更新$$J(\theta)=\mathbb{E}_{s\sim\rho^{\mu}}\left[Q_{\phi}(s,\mu_{\theta}(s))\right]\\\nabla_{\theta}J\approx\mathbb{E}_{s\sim\mathcal{D}}\left[\nabla_aQ_{\phi}(s,a)\mid_{a=\mu_{\theta}(s)}\nabla_{\theta}\mu_{\theta}(s)\right]$$
