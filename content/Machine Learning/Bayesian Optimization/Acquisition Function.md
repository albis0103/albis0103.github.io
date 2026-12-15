# Acquisition Function

上層：[[Obsidian Vault/Machine Learning/Bayesian Optimization/Bayesian Optimization|Bayesian Optimization]]。Surrogate 的後驗 $\mu_n,\sigma_n^2$ 見 [[Obsidian Vault/Machine Learning/Bayesian Optimization/Gaussian Process|Gaussian Process]]。

## 1. 角色

$\alpha(x \mathcal{D}_n)$ 以後驗 $(\mu_n,\sigma_n)$ 量化「在 $x$ 評估的價值」，下一點取

$$
x_{n+1}=\arg\max_{x\in\mathcal{X}}\alpha(x \mathcal{D}_n)
$$

- Exploitation：選目前表現最好附近（$\mu_n$ 大）。
- Exploration：選不確定性高的區域（$\sigma_n^2$ 大）。
- $\alpha$ 本身計算便宜，用 L-BFGS 搭配多起點，或隨機搜尋來最佳化。

**計算成本**：單次評估 $\alpha(x)$，$k(x,X)$ 需 $O(nd)$，$\sigma_n^2$ 的三角求解需 $O(n^2)$。最佳化 $\alpha$ 共評估 $M$ 次（多起點 × 迭代數），總成本 $O\big(M(n^2+nd)\big)$。

符號：$f^+=\max_iy_i$（目前最佳觀測值），$\Delta_n(x)=\mu_n(x)-f^+$，$\varphi,\Phi$ 為標準常態的 PDF、CDF。

## 2. Expected Improvement (EI)

超過目前最佳值的期望幅度：

$$
\mathrm{EI}_n(x)=\mathbb{E}_n\big[\max\big(f(x)-f^+, 0\big)\big]
$$

$\mathbb{E}_n$ 表示以 $\mathcal{D}_n$ 為條件的期望。設無雜訊（$f^+=\max_if(x_i)$）；有雜訊時常以 $\max_i\mu_n(x_i)$ 代替。

**推導**

後驗下 $f(x)\mid\mathcal{D}_n\sim\mathcal{N}(\mu_n,\sigma_n^2)$，常態隨機變數可寫成

$$
f(x)=\mu_n+\sigma_nZ,\qquad Z\sim\mathcal{N}(0,1)
$$

$$
f(x)-f^+=\underbrace{(\mu_n-f^+)}_{\Delta_n}+\sigma_nZ=\Delta_n+\sigma_nZ
$$

只有 $\Delta_n+\sigma_nZ>0$，即 $Z>-\Delta_n/\sigma_n$ 時，被積函數才非零：

$$
\mathrm{EI}_n=\int_{-\Delta_n/\sigma_n}^{\infty}(\Delta_n+\sigma_nz) \varphi(z) dz
=\underbrace{\Delta_n\int_{-\Delta_n/\sigma_n}^{\infty}\varphi(z) dz}_{\mathrm{A}}+\underbrace{\sigma_n\int_{-\Delta_n/\sigma_n}^{\infty}z \varphi(z) dz}_{\mathrm{B}}
$$

- **A**：$\int_a^\infty\varphi(z) dz=P(Z>a)$，所以
$$
P\Big(Z>-\frac{\Delta_n}{\sigma_n}\Big)=1-\Phi\Big(-\frac{\Delta_n}{\sigma_n}\Big)=\Phi\Big(\frac{\Delta_n}{\sigma_n}\Big) \Rightarrow \mathrm{A}=\Delta_n \Phi\Big(\frac{\Delta_n}{\sigma_n}\Big)
$$
- **B**：標準常態 [[Standard Normal Distribution]]：$\varphi(z)=\frac{1}{\sqrt{2\pi}}e^{-z^2/2}$，$\Phi(z)=P(Z\le z)$。因 $\varphi'(z)=-z\varphi(z)$：
$$
\int_{-\Delta_n/\sigma_n}^{\infty}z \varphi(z) dz=\big[-\varphi(z)\big]_{-\Delta_n/\sigma_n}^{\infty}=0+\varphi\Big(-\frac{\Delta_n}{\sigma_n}\Big)=\varphi\Big(\frac{\Delta_n}{\sigma_n}\Big) \Rightarrow \mathrm{B}=\sigma_n \varphi\Big(\frac{\Delta_n}{\sigma_n}\Big)
$$

所以 $\mathrm{EI}_n=\mathrm{A}+\mathrm{B}$：

$$
 \mathrm{EI}_n(x)=\Delta_n(x) \Phi\Big(\frac{\Delta_n(x)}{\sigma_n(x)}\Big)+\sigma_n(x) \varphi\Big(\frac{\Delta_n(x)}{\sigma_n(x)}\Big) 
$$

- 第一項在 $\mu_n$ 高時大 → exploitation。
- 第二項在 $\sigma_n$ 高時大 → exploration。
- $\sigma_n(x)=0$ 時 $\mathrm{EI}_n=\max(\Delta_n,0)$。

下一點：$x_{n+1}=\arg\max_{x\in\mathcal{X}}\mathrm{EI}_n(x)$。

## 3. Probability of Improvement (PI)

$$
\mathrm{PI}_n(x)=\Phi\Big(\frac{\mu_n(x)-f^+-\xi}{\sigma_n(x)}\Big)
$$

只考慮改善的機率，不考慮改善幅度，因此傾向過度 exploitation。

## 4. GP-UCB

$$
\mathrm{UCB}_n(x)=\mu_n(x)+\beta_n^{1/2} \sigma_n(x)
$$

在適當的 $\beta_n$ 排程下有 sublinear cumulative regret 的理論保證（Srinivas et al., 2010）。

## 5. 其他

- **Thompson Sampling**：從後驗抽一條樣本函數 $\tilde f\sim p(f\mid\mathcal{D}_n)$，取 $\arg\max\tilde f$。
- **資訊理論類**（Entropy Search、PES、MES）：選擇最能降低 $x^*$ 或 $f(x^*)$ 後驗熵的點。
- **Knowledge Gradient (KG)**：最大化評估一次後 $\max_x\mu_{n+1}(x)$ 的期望提升，有雜訊下表現最好。無 closed form，只能 Monte Carlo，計算上 inefficient。

$$
\mu^*_{n+1}=\max_{x'}\mu_{n+1}(x'),\qquad\mathrm{KG}_n(x)=\mathbb{E}_n\big[\mu^*_{n+1}-\mu^*_n\mid x_{n+1}=x\big],\qquad x_{n+1}=\arg\max_x\mathrm{KG}_n(x)
$$
