### Bellmen 期望算子（$\mathcal{T}^{\pi}$ ）
Bellmen 期望方程
$$v_{k+1}(s) = \sum_a\pi(a|s)\sum_{s'}p(s'|s, a)\left(r + \gamma v_k(s')\right)$$
用算子 (Operator)表示：吃 $v_k$ 吐 $v_{k+1}$ $$v_{k+1} = \mathcal{T}^{\pi}v_k$$

#### $\gamma$ Contraction
兩組不同 value function $u, v$ 經過 $\mathcal{T}^{\pi}$ 他們之間最大差距縮小成原本 $\gamma$ 倍$$||\mathcal{T}^{\pi}u-\mathcal{T}^{\pi}v||_{\infty }≤\gamma\;||u-v||_{\infty}$$
##### Proof
let $$\mathcal{T}^{\pi}v(s) = R^{\pi}(s) + \gamma\sum_{s'}P^{\pi}(s'|s,a)v(s')$$
so 
$$\left|(\mathcal{T}^{\pi}u)(s)-(\mathcal{T}^{\pi}v)(s)\right|\\=R^{\pi}(s) + \gamma\sum_{s'}P^{\pi}(s'|s,a)u(s')-R^{\pi}(s) + \gamma\sum_{s'}P^{\pi}(s'|s,a)v(s')\\=\gamma\left|\sum_{s'}P^{\pi}(s'|s,a)(u(s')-v(s')\right|≤\gamma\sum_{s'}P^{\pi}(s'|s,a)|u(s')-v(s')|\\=\gamma\sum_{s'}P^{\pi}(s'|s,a)||u(s')-v(s')||_{\infty}\\=\gamma||u(s') -v(s')||_{\infty}$$