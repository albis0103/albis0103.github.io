# BO Variants and Limitations

上層：[[Obsidian Vault/Machine Learning/Bayesian Optimization/Bayesian Optimization|Bayesian Optimization]]。

## 限制與對應變體

| 問題 | 原因 | 常見解法 |
|---|---|---|
| 高維（$d>20$） | GP 在高維的建模能力差，且 $\alpha$ 難以最佳化 | TuRBO（local trust region）、REMBO/ALEBO（隨機低維嵌入）、加性核 |
| 樣本數大 | $O(n^3)$（見 [[Obsidian Vault/Machine Learning/Bayesian Optimization/Gaussian Process|Gaussian Process]] §7） | Sparse GP、以 random forest（SMAC）或神經網路作 surrogate |
| 類別參數、條件（樹狀）參數 | 核函數依賴歐氏距離與連續平滑假設；類別無距離、條件維度不一致、$\alpha(x)$ 無法用梯度最佳化（詳見 [[Obsidian Vault/Machine Learning/Bayesian Optimization/Gaussian Process|Gaussian Process]] §6） | [[TPE]]、[[SMAC（Sequential Model-based Algorithm Configuration）]]；GP 搭配專用核（如 CoCaBO）加離散搜尋 |
| 平行評估 | 一次只提出一點 | Batch BO：q-EI、local penalization |
| 有限制條件 | 部分 $x$ 不可行 | Constrained BO：$\mathrm{EI}(x)\cdot\Pr[c(x)\le0]$ |
| 多目標 | 需權衡多個指標 | EHVI（Expected Hypervolume Improvement） |
| 評估成本可分級 | 可先用便宜的近似評估 | Multi-fidelity BO：Hyperband 結合 BO（BOHB） |

## 類別與條件參數：TPE、SMAC

GP 無法直接處理類別參數與條件參數（原因見 [[Obsidian Vault/Machine Learning/Bayesian Optimization/Gaussian Process|Gaussian Process]] §6），這類搜尋空間改用不依賴距離與梯度的 surrogate：

- [[TPE]]：生成式，建模 $p(x\mid y)$，各參數獨立估計密度。
- [[SMAC（Sequential Model-based Algorithm Configuration）]]：判別式，以 random forest 建模 $p(y\mid x)$。
