# Bayesian Optimization 重點筆記

**目標**：最佳化昂貴、無梯度的 black-box 函數 $x^*=\arg\max_x f(x)$，用最少評估次數找到最佳解。

**問題設定**：$x\in\mathcal{X}\subset\mathbb{R}^d$，$d\lesssim20$。
- Black-box：無解析形式，無梯度。
- 評估昂貴：例如訓練一次模型、跑一次資料庫 benchmark。
- 可能有雜訊：$y=f(x)+\varepsilon$，$\varepsilon\sim\mathcal{N}(0,\sigma_\varepsilon^2)$。
- 評估次數 $n$ 很小（數十到數百次）。



**兩個核心元件**
- **Surrogate model**（通常用 GP，見 [[Obsidian Vault/Machine Learning/Bayesian Optimization/Gaussian Process|Gaussian Process]]）：根據 $\mathcal{D}_n$ 給出後驗 $\mu_n(x)$（預測值）與 $\sigma_n(x)$（不確定性）。
- **Acquisition function $\alpha(x)$**（見 [[Obsidian Vault/Machine Learning/Bayesian Optimization/Acquisition Function|Acquisition Function]]）：用 $(\mu_n,\sigma_n)$ 決定下一個評估點，平衡 exploitation 與 exploration。

**Surrogate Model** ：用歷史觀測資料 $\mathcal{D}$ 建立機率模型取代真實目標 $f$ 
- 判別式模型 Discriminative Surrogate：直接擬合 $p(y|x)$
	- ex. [[Obsidian Vault/Machine Learning/Gaussian Process|Gaussian Process]], [[SMAC（Sequential Model-based Algorithm Configuration）]]
- 生成式模型 Generative Surrogate Model：擬合 $p(x|y)$ 跟 $p(y)$
	- ex. [[TPE]]

**常見 Acquisition**（$f^+=\max_i y_i$，$\Phi,\phi$ 為標準常態的 CDF、PDF）
- **EI**：$(\mu_n-f^+)\Phi(Z)+\sigma_n\phi(Z)$，$Z=\frac{\mu_n-f^+}{\sigma_n}$。最常用。
- **UCB**：$\mu_n+\beta\sigma_n$。
- **PI**：$\Phi(Z)$，容易過度利用。

**流程**
1. 初始取樣 $n_0$ 點並評估。
2. 擬合 GP。
3. 最大化 $\alpha(x)$ 得到 $x_{n+1}$。
4. 評估 $f(x_{n+1})$ 並更新 $\mathcal{D}$，回到步驟 2，直到預算用完。

> [!note]- 詳細演算法
> 輸入：搜尋空間 $\mathcal{X}$，預算 $N$，初始點數 $n_0$。
> 1. 以 Latin Hypercube / Sobol 取 $n_0$ 個初始點，評估得 $\mathcal{D}_{n_0}$。
> 2. for $n=n_0,\dots,N-1$：
>    1. 以 $\mathcal{D}_n$ 擬合 GP（最大化 marginal likelihood 更新超參數 $\theta$），得 $\mu_n,\sigma_n^2$。
>    2. 計算 $f^+=\max_iy_i$，定義 $\mathrm{EI}_n(x)$。
>    3. $x_{n+1}=\arg\max_{x\in\mathcal{X}}\mathrm{EI}_n(x)$。
>    4. 評估 $y_{n+1}=f(x_{n+1})+\varepsilon$。
>    5. $\mathcal{D}_{n+1}=\mathcal{D}_n\cup\lbrace (x_{n+1},y_{n+1})\rbrace$。
> 3. 回傳 $\arg\max_{x_i\in\mathcal{D}_N}y_i$（或 $\arg\max_x\mu_N(x)$）。

**限制與變體**（詳見 [[Obsidian Vault/Machine Learning/Bayesian Optimization/BO Variants and Limitations|BO Variants and Limitations]]）
- GP 複雜度為 $O(n^3)$，高維（$d \gtrsim 20$）效果差，可用 TuRBO 或 SAASBO。
- 類別參數（無距離）與條件參數（維度不一致）：GP 的核函數依賴歐氏距離，無法直接處理，搜尋空間含這類參數時改用 [[TPE]] 或 [[SMAC（Sequential Model-based Algorithm Configuration）]]（詳見 GP §6）。

**應用**：超參數調校、資料庫 knob tuning（OtterTune，見 [[Obsidian Vault/Machine Learning/Bayesian Optimization/BO for DB Knob Tuning|BO for DB Knob Tuning]]）、AutoML。

## 筆記地圖

- [[Obsidian Vault/Machine Learning/Bayesian Optimization/Gaussian Process|Gaussian Process]]：surrogate（先驗、核函數、後驗、超參數、複雜度，附錄為高斯條件分布證明）
- [[Obsidian Vault/Machine Learning/Bayesian Optimization/Acquisition Function|Acquisition Function]]：EI 推導、PI、UCB、TS、資訊理論類、KG
- [[Obsidian Vault/Machine Learning/Bayesian Optimization/BO Variants and Limitations|BO Variants and Limitations]]：高維、類別參數、平行、多目標等變體，TPE
- [[Obsidian Vault/Machine Learning/Bayesian Optimization/BO for DB Knob Tuning|BO for DB Knob Tuning]]：iTuned、OtterTune、ResTune，DOT 切入點

## BO vs ML

| BO | ML |
|---|---|
| 擬合 GP | 訓練模型（要最小化 loss，擬和資料） |
| $\mathcal{D}_n$: 少量資料 | 訓練集，大量資料 |
| 選最好路徑 $\in \mathcal{X}$ | 預測結果 |

## 參考文獻

- Frazier, *A Tutorial on Bayesian Optimization*, arXiv:1807.02811, 2018
- Shahriari et al., *Taking the Human Out of the Loop: A Review of Bayesian Optimization*, Proc. IEEE, 2016
- Rasmussen & Williams, *Gaussian Processes for Machine Learning*, MIT Press, 2006
