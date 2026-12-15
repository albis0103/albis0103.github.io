透過神經網路 $f_{Q^*}(s,a; \theta)$  approximate $Q^*(s,a)$ 
#### 問題設定
- 環境 MDP $(\mathcal{S},\mathcal{A},\mathcal{P},r,\gamma)$ ，目標最大化 $G_t = \sum_{k}\gamma^kr_{t+k+1}$ 
- 最佳價值函數滿足 Bellman Optimality Equation：$$Q^*(s,a)=\mathbb{E}_{s'}\left[r + \gamma\max_{a'}Q^*(s',a')|s,a\right]$$
- $\mathcal{S}$ 是高維空間（如影像），無法用表格儲存，改用參數化函數 $Q(s,a;\theta)$ 近似

#### Loss Function
將 [[Bellman Equation]] 視為回歸問題，最小化 TD error 的平方$$L(\theta) = \mathbb{E}_{(s,a,r,s')\sim\mathcal{D}}\left[(y - Q(s'a';\theta))^2\right]\\y=r+\gamma\max_{a'}Q(s',a';\theta^-)$$
#### 訓練機制
DQN 用兩個機制緩解 Q-Learning, 函數逼近、off-policy學習 三者結合的發散風險 Deadly Triad [[Deadly Triad]]
##### Experience Replay
- 把轉移 $(s,a,r,s')$ 存入容器固定的 buffer $D$，訓練時均勻隨機取樣 minibatch
- 打破連續樣本時間相關，更接近 i.i.d
##### Target Network
- 維持一組參數 $\theta^-$ 計算目標 $y$ ，每 $C$ 步 $\theta$ 複製一次（$\theta^- \leftarrow \theta$）

#### 演算法流程

1. 初始化 θ，並設 θ⁻ = θ，buffer D 為空。
2. 每個時間步，以 ε-greedy 選動作：以機率 ε 隨機選，否則選 argmax_a Q(s,a;θ)。ε 從 1.0 線性退火到約 0.1。
3. 執行動作，觀察 r 與 s'，把 (s,a,r,s') 存入 D。
4. 從 D 取樣 minibatch，計算 y，對 L(θ) 做一步梯度下降 (原論文使用 RMSProp)。
5. 每 C 步令 θ⁻ ← θ。

#### 特性
- 只適用離散動作空間，策略依賴 $\max_{a'}$ ，連續動作要用 DDPG, SAC等 actor-critic 方法
- $\max$ 造成 $Q$ 值 過度估計是 Double DQN 要修正的問題

### 主要改進變體

| 變體                   | 修改點                                                                                                  |
| -------------------- | ---------------------------------------------------------------------------------------------------- |
| Double DQN           | 用 online network 選動作、target network 評估：$$y=r+\gamma Q(s', \arg\max_{a'}Q(s',a'; \theta); \theta^-)$$ |
| Prioritized Replay   | 依 \|TD error\| 決定取樣機率，並用 importance sampling 修正偏差                                                    |
| Dueling DQN          | 將網路分成 V(s) 與 A(s,a) 兩個 stream：Q = V + A − mean_a A                                                   |
| Noisy Nets           | 用參數化雜訊層取代 ε-greedy 探索                                                                                |
| Distributional (C51) | 學習回報分佈 Z(s,a)，而非期望值                                                                                  |
| n-step returns       | 目標改用 n 步回報，加快獎勵傳播                                                                                    |
| Rainbow              | 整合上述六項改進                                                                                             |