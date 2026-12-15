
## 核心想法

價值函數定義為回報的期望：

$$V^\pi(s)=\mathbb{E}_\pi[G_t\mid S_t=s],\qquad G_t=\sum_{k=0}^{T-t-1}\gamma^k R_{t+k+1}$$

MC 方法直接用跟隨 $\pi$ 取樣出的完整 episode
$$
\begin{gathered}
\boldsymbol{s}^{(0)} \xrightarrow{\pi'(\boldsymbol{s}^{(0)})} \boldsymbol{s}^{(1)} \xrightarrow{\pi'(\boldsymbol{s}^{(1)})} \cdots \xrightarrow{\pi'(\boldsymbol{s}^{(H-1)})} \boldsymbol{s}^{(H)} \\
 \qquad R(\boldsymbol{s}^{(0)}, \pi'(\boldsymbol{s}^{(0)}), \boldsymbol{s}^{(1)}) \to \cdots \to R(\boldsymbol{s}^{(H-1)}, \pi(\boldsymbol{s}^{(H-1)}), \boldsymbol{s}^{(H)})
\end{gathered}
$$


以實際觀測到的 $G_t$ 的樣本平均估計這個期望，不需要環境模型轉移機率  $p(s',r\mid s,a)$：
- $N(s)$ ：state $s$ 被拜訪次數

$$V(s)\approx\frac{1}{N(s)}\sum_{i=1}^{N(s)}G^{(i)}(s)$$

寫成增量更新（constant-$\alpha$）：

$$V(S_t)\leftarrow V(S_t)+\alpha\big(G_t-V(S_t)\big)$$

動作價值 $Q^\pi(s,a)$ 的估計方式相同。

## 性質

- **只能用於 episodic task**：必須等到 episode 結束才能算出 $G_t$。
- **不 bootstrap**：更新目標是實際回報，不依賴 $V$ 對後繼狀態的估計，因此不需要 Markov 假設。
- **First-visit 與 every-visit**：first-visit MC 對每個 episode 只取 $s$ 第一次出現後的回報，估計量不偏。every-visit MC 有偏，但一致。
- **高變異數**：$G_t$ 累積了整條軌跡中所有隨機的轉移、動作與獎勵，變異數隨 horizon 增長。

## MC Control

用 MC 估計 $Q$ 再做 policy improvement。需要探索機制：exploring starts，或 $\varepsilon$-soft policy。滿足 GLIE（Greedy in the Limit with Infinite Exploration）時可收斂到 $Q^*$。

## Off-policy MC

用行為策略 $b$ 產生資料，估計目標策略 $\pi$，需要 importance sampling ratio：

$$\rho_{t:T-1}=\prod_{k=t}^{T-1}\frac{\pi(A_k\mid S_k)}{b(A_k\mid S_k)}$$

- **Ordinary IS**：$\frac{1}{N}\sum_i \rho^{(i)}G^{(i)}$，不偏，但變異數可能無界。
- **Weighted IS**：$\frac{\sum_i\rho^{(i)}G^{(i)}}{\sum_i\rho^{(i)}}$，有偏但一致，實務上變異數小得多。

## 與 TD 的 bias–variance 取捨

| |更新目標|Bias|Variance|
|---|---|---|---|
|MC|$G_t$|無|高|
|TD(0)|$R_{t+1}+\gamma V(S_{t+1})$|有（來自 $V$ 的誤差）|低|

$n$-step return、TD($\lambda$) 與 GAE 在兩者之間插值，$\lambda=1$ 時等價於 MC。

## Policy Gradient 中的 MC 估計

由 policy gradient theorem，

$$\nabla_\theta J(\theta)=\mathbb{E}_{\pi_\theta}\Big[\sum_{t}\nabla_\theta\log\pi_\theta(A_t\mid S_t),G_t\Big]$$

REINFORCE 用 $N$ 條取樣軌跡的平均來估計這個期望，是無偏估計，變異數高。加入只依賴狀態的 baseline $b(s)$ 後：

$$\mathbb{E}_{a\sim\pi_\theta}\big[\nabla_\theta\log\pi_\theta(a\mid s),b(s)\big]=0$$

因此梯度估計仍然不偏，但變異數下降。取 $b(s)=V^{\pi}(s)$ 即得 advantage $G_t-V^\pi(S_t)$，這是 actor-critic 的出發點。

Monte Carlo Tree Search 也屬同一家族：它用 rollout 的平均回報估計樹中各節點的價值。

需要的話，我可以接著推導 off-policy IS 的變異數問題，或 baseline 不影響偏差的完整證明。