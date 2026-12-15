語意通道雜湊

Prompt type 檢索
- Real - valued: float + cosine similarity
- Hashing (CMH): Hamming distance找出差多少碼

3 gap
- Modality gap
- semantic gap
- space gap: real valued v.s. Hamming space

Hammig space: 
- $\Omega = 2^k$ 
- Discrete similarity
- $d \sim Bin(k, \frac{1}{2})$

ˋ距離越遠能用碼越好

problem 
- space compression
	- 負樣本: k /2
- Push apart: 不相干樣本推到 $k$ ，會浪費空間

problem 2：空間震盪
- $\lambda$ 最佳漢民距離
- 震盪：學習率太大

solution
- space compresison
	- $S = 0$ case: 負樣本放$k/2$ 到$k$ 
- loss 震盪
	- contain integer
- Triplet - Margin loss: 語意通道有上下屆

實驗設計
- Base line ; 5 shallow model, 10 deep model
- 15 baseline 只改 loss + 3.5pp
- Ablation

問題是否重要
- 正交相約與push apart: 不該相似的bit 是藍色，

優點
- Hamming space研究缺口
- 容易重現
- 問題真實存在
限制
- 依然輸給SOTA

結論：
- SCH：完全、部分、無 cases將 樣本完全分配到和明空間

資料集
- 取子集
	- 規模小
	- 下結論會限制
	- 
  

