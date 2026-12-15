##### 問題定義
給定長度 $n$ 整數陣列 $a[0..n-1]$ ，求連續子陣列 $a[i..j]$ 最大元素合
$$\max_{0<i≤j<n}\sum_{j=i}^ja_k$$

##### Kadane algorithm solution
$f(j)$ 表示以索引 $j$ 結尾的所有連續子陣列中最大和
$$f(j) = \max(a_j,f(j-1) + a_j),\;f(0)=a_0$$
最佳子結構：
-  $if \;f(j-1) <0$，總合只會變小，改成從 $j$ 開始
- $otherwise:f(j-1) + a_j$ 