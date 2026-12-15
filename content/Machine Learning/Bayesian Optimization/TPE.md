# TPE（Tree-structured Parzen Estimator）

TPE 是 Bergstra et al.（NeurIPS 2011）提出的 SMBO（Sequential Model-Based Optimization）方法。它是 Hyperopt 的核心演算法，也是 Optuna 的預設 sampler。

## 1. 與 GP-based BO 的建模差異

設要最小化 $f(x)$，已觀測資料為 $\mathcal{D}={(x_i,y_i)}_{i=1}^n$。

- GP-based BO 直接建模 $p(y\mid x)$。
- TPE 反向建模，建模 $p(x\mid y)$ 與 $p(y)$ 擬合 $p(y|x)$ ：

$$p(y\mid x)=\frac{p(x\mid y),p(y)}{p(x)}$$

## 2. 兩個密度函數

先門檻 Threshold $y^*$ ，使 $p(y<y^*)=\gamma$。$\gamma$ 通常設 0.1～0.25。再定義：

$$  
p(x\mid y)=\begin{cases} \ell(x) & y<y^* \\ g(x) & y\ge y^* \end{cases}  
$$

- $\ell(x)$ 由 ${x_i : y_i<y^*}$（表現好的設定）擬合，對應利用
- $g(x)$ 由 ${x_i : y_i\ge y^*}$（表現差的設定）擬合，對應探索

## 3. 從 Expected Improvement 推導 Acquisition function

$$\mathrm{EI}_n(x)=\mathbb{E}_n\big[\max\big(f(x)-f^+, 0\big)\big]$$

$$  
\mathrm{EI}_{y^*}(x)=\int_{-\infty}^{y^*}(y^*-y)\;p(y\mid x),dy=\frac{1}{p(x)}\int_{-\infty}^{y^*}(y^*-y)\;p(x\mid y),p(y),dy  
$$

其中 $p(x)=\gamma,\ell(x)+(1-\gamma),g(x)$。積分區間內 $p(x\mid y)=\ell(x)$，所以分子為：

$$  
\ell(x)\int_{-\infty}^{y^*}(y^*-y)\;p(y)\;dy=\ell(x)\big(\gamma y^*-\textstyle\int_{-\infty}^{y^*}y\;p(y)\;dy\big)  
$$  

括號內是與 $x$ 無關的常數，所以：

$$  
\mathrm{EI}_{y^*}(x);\propto;\Big(\gamma+(1-\gamma),\frac{g(x)}{\ell(x)}\Big)^{-1}  
$$

EI 對 $\ell(x)/g(x)$ 單調遞增，因此最大化 EI 等價於最大化密度比 $\ell(x)/g(x)$。這個比值大的位置，在好設定下機率高，在差設定下機率低。

## 4. Parzen estimator 與 "Tree-structured"

Parzen Estimator 的做法是「在每個觀測點上放一座小鐘形曲線（常態分佈），再全部疊加平均」：

  

$$\hat{p}(x) = \frac{1}{m+1}\Big(\underbrace{\pi(x)}_{\text{先驗底色}} + \sum_{j=1}^{m}\underbrace{\mathcal{N}(x;\mu_j,\sigma_j^2)}_{\text{第 }j\text{ 個觀測點的小鐘形曲線}}\Big)$$

- 頻寬 $\sigma_j$ 取該點與左右相鄰點距離的較大者，並限制上下界。
- 類別型參數改用帶先驗平滑的 categorical 分佈。

**Tree-structured** 指搜尋空間可含條件式超參數，例如選了某個 optimizer 才有 momentum。TPE 沿樹狀結構，對每個活躍的維度分別估計一維密度，使 $\ell(x)$ 與 $g(x)$ 是各維度密度的乘積（維度間獨立）。

## 5. 演算法流程

1. 先隨機取樣 $n_{\text{startup}}$ 個點並評估。
2. 依 $y$ 排序，取前 $\gamma$ 比例為好、其餘為差，擬合 $\ell(x)$ 與 $g(x)$。
3. 從 $\ell(x)$ 抽取 $N$ 個候選點，計算各點的 $\ell(x)/g(x)$。
4. 取比值最大者評估 $f$，加入 $\mathcal{D}$，回到步驟 2。

步驟 3 從 $\ell$ 而非全域抽樣，可使候選點集中在已知的好區域。

## 6. 實作參數

|實作|$\gamma$|候選數|初始隨機點|
|---|---|---|---|
|Hyperopt|0.25|24|20|
|Optuna `TPESampler`|$\min(\lceil 0.1n\rceil,25)$|24|10|

## 7. 限制

- 維度獨立的假設無法捕捉參數間的交互作用。Optuna 的 `multivariate=True` 可改用多變量 KDE 緩解。
- $\gamma$ 與頻寬對探索與利用的平衡很敏感。
- 目標含高噪聲時，好與壞的劃分不穩定。
- 在連續且參數數量很少的問題上，通常不如 GP-based BO 的樣本效率。優勢在於複雜條件空間、類別型與混合型參數，以及計算成本隨 $n$ 近線性成長。

需要的話，我可以接著補 Hyperopt/Optuna 的最小程式範例，或用小型一維實驗畫出 $\ell(x)$、$g(x)$ 與 $\ell/g$ 的圖。