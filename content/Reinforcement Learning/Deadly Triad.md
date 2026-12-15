
Sutton & Barto（Ch. 11）定義的三要素是：

1. **函數逼近**（泛化到未見的狀態）
2. **Bootstrapping**（目標含自身估計）
3. **Off-policy 訓練**（資料分佈 $\ne$ target policy 的分佈）

Q-learning 本身已含 2 和 3，再加上 1 就湊齊三者。**三者同時存在時才有發散風險，任兩者組合不會**：

|缺少的要素|為何穩定|
|---|---|
|函數逼近（tabular）|逐項 contraction，收斂到 $Q^*$|
|Bootstrapping（Monte Carlo）|是真實 MSE 的梯度下降，收斂|
|Off-policy（on-policy semi-gradient TD）|$A$ 正定，線性情況收斂|

#### 最小反例（Tsitsiklis & Van Roy）

兩個狀態 $s_1, s_2$，特徵 $\phi(s_1)=1,\ \phi(s_2)=2$，$V_\theta(s)=\theta\,\phi(s)$。唯一轉移為 $s_1 \to s_2$，獎勵為 0。因為 off-policy，只更新 $s_1$：

$$\delta = 0 + \gamma \cdot 2\theta - \theta,\qquad \theta \leftarrow \theta\,\bigl(1 + \alpha(2\gamma - 1)\bigr)$$

當 $\gamma > 1/2$ 時 $|\theta| \to \infty$。真實價值是 0（$\theta=0$ 本來就是正確解），卻仍然發散。原因是：$s_1$ 的更新把 $\theta$ 推大，$s_2$ 的估計值隨之放大得更多，而 $s_2$ 又是 $s_1$ 的目標，形成正回饋；on-policy 時 $s_2$ 也會被更新並拉回，才打破這個迴圈。

Baird's counterexample（7 狀態、8 維線性特徵）展示了同樣的現象，即使 $\alpha$ 很小、更新同步進行也會發散。

### 緩解方法

- **Target network**：以固定的 $\theta^-$ 計算目標，$\delta = r + \gamma \max_{a'} Q_{\theta^-}(s',a') - Q_\theta(s,a)$，降低目標隨 $\theta$ 的連動（正回饋迴圈變慢，但沒有消除）。
- **Experience replay**：打散時間相關性，但回放分佈更偏離 $d_\pi$，並未解決 off-policy 問題。