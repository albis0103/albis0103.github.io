# Gaussian Process

上層：[[Obsidian Vault/Machine Learning/Bayesian Optimization/Bayesian Optimization|Bayesian Optimization]]

## 1. 定義

GP 是函數的機率分布：對任意有限個輸入 $x_{1:n}$，函數值 $(f(x_1),\dots,f(x_n))^\top$ 聯合服從多元高斯分布。GP 由兩個函數決定：

- 均值函數 $\mu_0(x)=\mathbb{E}[f(x)]$
- 核函數 $k(x,x')=\mathrm{Cov}\big(f(x),f(x')\big)$，必須為正半定（PSD）

記為 $f\sim\mathcal{GP}(\mu_0,k)$。

## 2. 核函數

核函數編碼先驗假設：$x,x'$ 越近，$k(x,x')$ 越大，$f(x)$ 與 $f(x')$ 越相關。

| 核函數        | 形式                                                                                       | 樣本函數性質          |
| ---------- | ---------------------------------------------------------------------------------------- | --------------- |
| RBF        | $$\sigma_f^2\exp\Big(-\sum_{i=1}^d\dfrac{(x_i-x_i')^2}{2\ell_i^2}\Big)$$                 | 無限次可微；對實際系統假設過強 |
| Matérn-5/2 | $$\sigma_f^2\big(1+\sqrt5 r+\tfrac53 r^2\big)e^{-\sqrt5 r},\\ r=\lVert x-x'\rVert/\ell$$ | 二次可微；BO 實務常用    |

- $\ell_i$（length-scale）：相關性隨距離衰減的速度，越大越平滑。每維一個 $\ell_i$ 稱為 ARD。
- $\sigma_f^2$：輸出振幅。

## 3. 先驗與觀測模型

令 $X=x_{1:n}$，$K=k(X,X)\in\mathbb{R}^{n\times n}$：

$$
f(X)\sim\mathcal{N}\big(\mu_0(X), K\big)
$$

![[IMG_3521 2.jpg|415]]

找到藍色 Mean function 希望陰影面積最小
![[IMG_3522.jpg|418]]
![[IMG_3523.jpg|427]]



實務上均值函數取常數 $\mu_0(x)=\mu$。

觀測模型：$y_i=f(x_i)+\varepsilon_i$，$\varepsilon_i\overset{\text{i.i.d.}}{\sim}\mathcal{N}(0,\sigma_\varepsilon^2)$，且 $\varepsilon\perp f$。

## 4. 後驗

給定 $\mathcal{D}_n=\lbrace (x_i,y_i)\rbrace_{i=1}^n$，$\mathbf{y}=y_{1:n}$。因 $\varepsilon\perp f$，$\mathrm{Cov}(\mathbf{y},\mathbf{y})=K+\sigma_\varepsilon^2I\equiv K_y$，聯合分布為

$$
\begin{bmatrix}\mathbf{y}\\ f(x)\end{bmatrix}\sim\mathcal{N}\left(\begin{bmatrix}\mu_0(X)\\ \mu_0(x)\end{bmatrix},\begin{bmatrix}K_y & k(X,x)\\ k(x,X) & k(x,x)\end{bmatrix}\right)
$$

套用多元高斯條件分布公式（證明見 [[Proof of Conditional Mean & Covariance]]）：

$$
f(x)\mid\mathcal{D}_n\sim\mathcal{N}\big(\mu_n(x),\sigma_n^2(x)\big)
$$

$$
\mu_n(x)=\mu_0(x)+k(x,X) K_y^{-1}\big(\mathbf{y}-\mu_0(X)\big)
$$

$$
\sigma_n^2(x)=k(x,x)-k(x,X) K_y^{-1} k(X,x)
$$

- $\mu_n(x)$ 是各觀測點核函數的加權和：$\mu_n(x)=\mu_0(x)+\sum_{i=1}^n\alpha_i k(x_i,x)$，$\boldsymbol{\alpha}=K_y^{-1}(\mathbf{y}-\mu_0(X))$（與 [[Obsidian Vault/Machine Learning/Bayesian Optimization/Acquisition Function|Acquisition Function]] 的 $\alpha(x)$ 無關）。
- $\sigma_n^2(x)$ 不依賴 $\mathbf{y}$，只取決於輸入點位置：離資料越遠，$k(x,X)\to0$，$\sigma_n^2(x)\to\sigma_f^2$。BO 的 exploration 就靠這個。

## 5. 超參數學習

$\theta=(\ell_{1:d},\sigma_f,\sigma_\varepsilon)$，最大化 log marginal likelihood：

$$
\log p(\mathbf{y}\mid X,\theta)=-\tfrac12\big(\mathbf{y}-\mu_0(X)\big)^\top K_y^{-1}\big(\mathbf{y}-\mu_0(X)\big)-\tfrac12\log\lvert K_y\rvert-\tfrac n2\log 2\pi
$$

- 第一項：資料擬合。第二項：複雜度懲罰（模型越彈性，$\lvert K_y\rvert$ 越大）。
- 目標函數非凸，用 L-BFGS 搭配多次隨機初始化。

## 6. 限制

### 計算與維度

- 擬合需分解 $K_y$：時間 $O(n^3)$，記憶體 $O(n^2)$。預測時均值 $O(n)$、變異數 $O(n^2)$。
- 高維（$d\gtrsim20$）建模能力差，平穩核的距離度量失效。

### 無法直接處理類別參數與條件參數

標準 GP 的核心依賴「歐氏距離」與「連續平滑假設」，因此有三個根本限制：

**1. 類別之間沒有距離與順序。** RBF 核 $k(x_1,x_2)=\sigma_f^2\exp\big(-\frac{\lVert x_1-x_2\rVert^2}{2\ell^2}\big)$ 假設「數值越接近，函數值越接近」。
- 整數編碼 `Adam=1, SGD=2, RMSprop=3`：GP 會認為 SGD 剛好夾在 Adam 與 RMSprop 中間，且 Adam 與 RMSprop 距離較遠，這沒有意義。
- One-Hot 編碼：維度隨類別數增加，且任兩個不同類別的距離恆相同，失去平滑內插。

**2. 無法用梯度最佳化 $\alpha(x)$。** 一般做法是用梯度上升（L-BFGS）在連續空間求 $\alpha(x)$ 最大值。
- `Adam` 與 `SGD` 之間沒有中間值可以微分。
- 混合空間（選 Adam 調 learning rate，選 SGD 調 momentum）需對每種離散組合各自最佳化，組合數指數成長。

**3. 樹狀條件結構使 $K(X,X)$ 無法定義。** 選 SGD 才有 `momentum`，選 Adam 則沒有該維度。兩筆資料的維度不一致時，標準核的距離無定義，共變異數矩陣算不出來。

**繞過的方法**：Categorical / Hamming kernel 搭配離散組合的窮舉或啟發式搜尋（BoTorch 有 mixed / categorical 支援），以及專為樹狀空間設計的核（如 Jenatton et al., 2017）。GP 擬合仍是 $O(n^3)$，$\alpha(x)$ 的最佳化則要處理離散組合，參數一多就非常慢。因此這類搜尋空間通常改用 TPE 或 SMAC，見 [[Obsidian Vault/Machine Learning/Bayesian Optimization/BO Variants and Limitations|BO Variants and Limitations]]。

## 進階（BO 不必需）

**其他核與均值函數**
- Matérn-$\nu$：$\lceil\nu\rceil-1$ 次均方可微；$\nu=\tfrac12$ 為 Ornstein–Uhlenbeck 過程。
- Periodic：$\sigma_f^2\exp\Big(-\dfrac{2\sin^2(\pi\lvert x-x'\rvert/p)}{\ell^2}\Big)$，週期為 $p$。
- Linear：$\sigma_b^2+\sigma_v^2x^\top x'$，等價於貝氏線性迴歸。
- 核的和與乘積仍是合法核，可組合出複合結構（趨勢 + 週期）。
- 均值函數可取 $\mu_0(x)=\mu+\sum_{i=1}^p\beta_i \psi_i(x)$（$\psi_i$ 為基底函數）。

**其他後驗形式**
- 多個測試點 $X_{*}$：後驗共變異數 $k(X_{*},X_{*})-k(X_{*},X)K_y^{-1}k(X,X_{*})$。
- 無雜訊（$\sigma_\varepsilon^2=0$）：$K_y=K$。預測含雜訊的 $y_{*}$：變異數再加 $\sigma_\varepsilon^2$。
- $\mu_0=0$ 時，$\mu_n$ 數值上等同 kernel ridge regression（正則化係數 $\sigma_\varepsilon^2$），形式同 Representer Theorem。

**Marginal likelihood 的梯度**

$$
\frac{\partial}{\partial\theta_j}\log p(\mathbf{y}\mid X,\theta)=\tfrac12 \mathrm{tr}\Big[\big(\boldsymbol{\alpha}\boldsymbol{\alpha}^\top-K_y^{-1}\big)\frac{\partial K_y}{\partial\theta_j}\Big]
$$

**Weight-space view**：設 $f(x)=\phi(x)^\top\mathbf{w}$，$\mathbf{w}\sim\mathcal{N}(\mathbf{0},\Sigma_p)$，則 $f$ 是 GP，核為 $k(x,x')=\phi(x)^\top\Sigma_p \phi(x')$。反向由 Mercer 定理，任一核對應（可能無限維的）特徵映射，RBF 對應無限多個基底函數，所以 GP 是 kernel trick 的機率版。單隱藏層、寬度 $\to\infty$、權重 i.i.d. 的神經網路，其先驗收斂到 GP（Neal, 1996），延伸出 NNGP 與 NTK。

**存在性**：高斯分布的邊際仍是高斯，任意子集取邊際結果相容，Kolmogorov 擴張定理保證 GP 存在。

**大 $n$ 與非高斯**
- $n\gtrsim10^4$ 需近似：Sparse GP / inducing points（SoR、FITC、SVGP）、Random Fourier Features、KISS-GP / SKI。
- 非高斯概似（如分類）：後驗無解析解，需 Laplace、EP 或變分推論。
- 高維：ARD 或 Deep Kernel Learning。

**應用**：貝氏最佳化、空間統計（kriging 即 GP 迴歸）、時間序列插值、surrogate modeling。
