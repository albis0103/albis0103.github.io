
## 定義

這裡的 **model** 指環境的轉移與獎勵動態：

$$p(s',r\mid s,a)\quad\text{或}\quad \hat P(s'\mid s,a),\ \hat R(s,a)$$

- **Model-based**：agent 擁有（已知）或學習環境 model，並利用它做規劃（planning），例如模擬未來軌跡、做 Bellman backup。
- **Model-free**：agent 不建構也不使用 model，直接從與環境互動取得的樣本 $(s,a,r,s')$ 學習價值函數或策略。

## Model-based

兩種情形：

1. **Model 已知**（如圍棋規則、模擬器）：直接用 DP（value iteration、policy iteration）、MCTS、MPC 等規劃方法。
	- Model - based Estimation
		1. for each $x$ extimate $\hat P (x|y) = \frac{\text{count } x^i=x\text{ and }y^i=y}{\text{count }y^i=y}$
		2. $\hat E[f(x)|y] = \sum_z\hat P(x|y)f(x)$ 
2. **Model 需學習**：用資料擬合 $\hat p_\phi(s',r\mid s,a)$（監督式學習，最大化 $\log\hat p_\phi$ 或最小化預測誤差），再用它規劃或產生模擬資料。
	- Mode - free Estimation：不算$\hat P(x|y)$ based on sample$$\hat E[f(x)|y] = \frac{1}{\text{count }y^i=y}\sum_{x^i = x \text{ and }y^i=y}f(x^i)$$

常見用法：

- **Dyna**：真實轉移同時更新價值函數與 model，再用 model 產生的模擬轉移額外更新價值函數。
- **MPC**：每步用 model 在有限 horizon 內最佳化動作序列，只執行第一個動作。
- **Dreamer / MuZero / PETS / MBPO**：以學到的（latent）model 做規劃或策略學習。

優缺點：

- 樣本效率高：一筆真實資料可被 model 重複利用。
- 可遷移：reward 改變時，model 仍可重用。
- 缺點：**model error 會被規劃放大**（compounding error），長 horizon rollout 偏差累積；漸近表現可能受限於 model 的偏差。

## Model-free

- **Value-based**：MC、TD、SARSA、Q-learning、DQN，學 $Q(s,a)$。
- **Policy-based**：REINFORCE、PPO、TRPO，直接優化 $\pi_\theta$。
- **Actor-critic**：A2C、SAC、DDPG，結合兩者。

優缺點：

- 實作簡單，不受 model bias 影響，漸近表現通常較好。
- 缺點：樣本效率低，通常需要大量互動。

## 比較

||Model-based|Model-free|
|---|---|---|
|學習對象|$\hat p,\hat R$ + 價值/策略|價值函數或策略|
|樣本效率|高|低|
|主要誤差來源|model bias、compounding error|高變異數、需大量樣本|
|計算成本|規劃步驟昂貴|每步更新便宜|
|例子|Dyna、MPC、MuZero、Dreamer|Q-learning、DQN、PPO、SAC|

## 與前面內容的對應

- **DP**（value iteration 等）需要完整 model，屬 model-based。
- **MC、TD、SARSA、Q-learning** 都只用取樣得到的轉移，屬 model-free。
- 分類標準是「是否使用 model」，而不是 on-policy / off-policy，這是兩個獨立的維度。例如 Q-learning 是 model-free 且 off-policy，MPC 是 model-based。

需要的話，我可以接著說明 Dyna-Q 的演算法流程，或 model-based 中 compounding error 的分析。