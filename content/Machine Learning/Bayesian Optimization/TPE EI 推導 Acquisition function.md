這條推導是整篇 TPE 論文最精妙的代數魔術。我們只要抓住**三個核心替換**，就能從你寫的期望值公式一路推到 $\ell(x)/g(x)$。

  

### 第 0 步：先對齊符號（最小化 vs. 最大化）

你貼出的公式是**最大化**問題（數值越大越好，超過當前最佳 $f^+$ 才有進步）：

  

$$\mathrm{EI}_n(x) = \mathbb{E}_n\big[\max\big(f(x) - f^+,\, 0\big)\big]$$

TPE 論文習慣寫成**最小化**問題（$y = f(x)$ 越小越好，低於門檻 $y^*$ 才有進步），所以把裡面的減法反過來、把符號對齊：

  

- 函數值 $f(x) \rightarrow y$
    
- 門檻值 $f^+ \rightarrow y^*$
    
- 期望值 $\mathbb{E}_n[\cdot] \rightarrow$ 對後驗機率密度 $p(y \mid x)$ 做積分
    

於是你的公式就變成積分形式：

  

$$\mathrm{EI}_{y^*}(x) = \int_{-\infty}^{\infty} \max(y^* - y,\, 0)\, p(y \mid x)\, dy$$

因為當 $y \ge y^*$ 時，$\max(y^* - y, 0) = 0$，所以積分上限直接砍到 $y^*$ 就好：

  

$$\mathrm{EI}_{y^*}(x) = \int_{-\infty}^{y^*} (y^* - y)\, p(y \mid x)\, dy$$

### 第 1 步：用貝氏定理把 $p(y \mid x)$ 翻轉

TPE 沒有直接算 $p(y \mid x)$，所以用 Bayes 定理代換掉它：

  

$$p(y \mid x) = \frac{p(x \mid y)\, p(y)}{p(x)}$$

代進積分式裡（因為 $p(x)$ 跟積分變數 $y$ 無關，可以直接提到積分外面）：

  

$$\mathrm{EI}_{y^*}(x) = \frac{1}{p(x)} \int_{-\infty}^{y^*} (y^* - y)\, p(x \mid y)\, p(y)\, dy$$

### 第 2 步：利用「積分範圍」消掉 $p(x \mid y)$

看清楚積分範圍是 **$y$ 從 $-\infty$ 到 $y^*$**，也就是在這個積分區間內，永遠滿足 **$y < y^*$**。

  

而 TPE 對 $p(x \mid y)$ 的定義是：

  

$$p(x \mid y) = \begin{cases} \ell(x) & \text{當 } y < y^* \\ g(x) & \text{當 } y \ge y^* \end{cases}$$

既然整個積分過程都處在 $y < y^*$ 的世界裡，**$p(x \mid y)$ 就直接等於 $\ell(x)$**！而且 $\ell(x)$ 只跟 $x$ 有關、跟 $y$ 無關，可以直接提出積分外面：

  

$$\mathrm{EI}_{y^*}(x) = \frac{\ell(x)}{p(x)} \int_{-\infty}^{y^*} (y^* - y)\, p(y)\, dy$$

把括號拆開來看後面那串積分：

  

$$\int_{-\infty}^{y^*} (y^* - y)\, p(y)\, dy = y^* \underbrace{\int_{-\infty}^{y^*} p(y)\, dy}_{\text{這就是 } \gamma} - \int_{-\infty}^{y^*} y\, p(y)\, dy$$

**關鍵發現**：這一整串 $\Big(\gamma y^* - \int_{-\infty}^{y^*} y\, p(y)\, dy\Big)$ 裡面**完全沒有出現 $x$**！不管你挑哪個候選點 $x$，它都是一個固定常數，我們直接叫它 **$C$**。

  

現在式子瞬間縮水成：

  

$$\mathrm{EI}_{y^*}(x) = \frac{\ell(x)}{p(x)} \cdot C$$

### 第 3 步：把分母 $p(x)$ 展開，分子分母同除 $\ell(x)$

根據全機率定理（Law of Total Probability），分母 $p(x)$ 可以拆成「好學生組」與「壞學生組」的加權平均：

  

$$p(x) = p(x \mid y < y^*)\, p(y < y^*) + p(x \mid y \ge y^*)\, p(y \ge y^*) = \gamma\, \ell(x) + (1 - \gamma)\, g(x)$$

把這個分母代回去：

  

$$\mathrm{EI}_{y^*}(x) = \frac{\ell(x) \cdot C}{\gamma\, \ell(x) + (1 - \gamma)\, g(x)}$$

最後一步代數技巧：**分子和分母同時除以 $\ell(x)$**：

  

$$\mathrm{EI}_{y^*}(x) = \frac{C}{\gamma + (1 - \gamma)\, \dfrac{g(x)}{\ell(x)}}$$

### 結論：為什麼最終變成最大化 $\ell(x)/g(x)$？

觀察上面最後那個式子，除了 $\dfrac{g(x)}{\ell(x)}$ 以外，**$C$ 和 $\gamma$ 全都是常數**：

  

- 當 $\dfrac{\ell(x)}{g(x)}$ **越大** $\implies$ 倒數 $\dfrac{g(x)}{\ell(x)}$ 就**越小**。
    
- 分母變小 $\implies$ 整個 $\mathrm{EI}_{y^*}(x)$ 的數值就**越大**。
    

因為這兩者之間是**嚴格單調遞增**的對應關係，我們根本不需要算出 $C$ 到底是多少，**找 $\mathrm{EI}_{y^*}(x)$ 的最大值，就百分之百等價於找 $\dfrac{\ell(x)}{g(x)}$ 的最大值**。這就是 TPE 的 Acquisition Function 的由來！