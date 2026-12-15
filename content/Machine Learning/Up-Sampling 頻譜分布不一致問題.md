
輸入序列 $x[n]$ ，做離散傅立葉轉換 [[DFT (Discrete Fourier Transform)]] 週期 $2\pi$ $$X(\omega) = \sum_nx[n]\cdot e^{-j\omega n}$$
$s = 2$ Up-Sampling，得到: ($m = 2n$)
$$x_{up}[m] = x[\frac{m}{2}]$$
帶入 DFT：
$$x_{up}(\omega) = \sum_mx_{up}[m]\cdot e^{-j\omega m} = \sum_mx_{up}[m]\cdot e^{-j\omega (2n)} = X(2\omega)$$

![[Pasted image 20261108114121.png]]

- 時間拉長會壓縮頻率 ($\omega \rightarrow 2\omega$)，壓縮後除了原本的內容 (baseband)，會在 $±\omega$ 出現副本
- 影像偽陰影加深