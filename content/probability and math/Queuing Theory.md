用隨機過程分析「Arrive, Wait, Service, Wait」的數學框架。目標是 Arrive 過程與 Service 過程的機率分布以知，推導穩態效能

#### 基本符號與參數
##### Kendall 符號
- $A$  到達時間分布
	- $M$ 指數分布（Poisson, Markovian），D 固定值，G 一般分布
- $S$ 服務時間分布，$E[S]=\frac{1}{\mu}$
- $c$  伺服器數量
	- Single-server or Multiserver
##### 基本參數
- $\lambda$ 平均到達率
- $\mu$ 單一伺服器平均服務率 $\mathbb E[S] = \frac{1}{\mu}$ 
- $\rho = \frac{\lambda}{c\cdot \mu}$ 使用率 Utilization，$\rho < 1$ 佇列才收斂
- $L, L_q$：平均顧客數量（系統中、queue中）
- $W, W_q$：平均停留時間（系統中、queue中）

#### Little's Law
任何穩態系統成立，不依賴到達分布 $A$ 或 服務分布 $S$ ，也不依賴排隊規則 $D$ 
$$L = \lambda W,\;L_q=\lambda W_q$$
ex. 工廠每天生產 $1000$ 個產品，生產過程要 $5$ 天，所以：
$$L=5\cdot1000=5000$$
這家工廠至少需要 $5000$ 個產品正在或等待生產，才能保持系統正常

#### M/M/1 
- 系統狀態 $N(t)$ 是 生減過程（Birth-death Process）
- M/M/1的 global balence equation ，流入量$=$ 流出量 $$\frac{dp_n}{dt} = \underbrace{\lambda p_{n-1} + \mu p_{n+1}}_{\text{流入}} - \underbrace{(\lambda+\mu)\,p_n}_{\text{流出}}=0$$$$\begin{cases}(\lambda+\mu)\;p_n = \mu p_{n+1}+\lambda p_{n-1}, &n≥1\\\lambda p_0=\mu p_1, &n=0\end{cases}$$
**步驟 1：從 $n=0$ 得到 $p_1$ 與 $p_0$ 的關係**

$n=0$ 的方程是 $\lambda p_0 = \mu p_1$，所以：

$$p_1 = \frac{\lambda}{\mu}\,p_0 = \rho\,p_0$$

**步驟 2：逐步推到 $p_2, p_3,\dots$**

代入 $n=1$ 的方程：

$$(\lambda+\mu)\,p_1 = \lambda p_0 + \mu p_2$$

步驟 1 給出 $\lambda p_0 = \mu p_1$，代入右邊：

$$(\lambda+\mu)\,p_1 = \mu p_1 + \mu p_2$$

兩邊同減 $\mu p_1$：

$$\lambda p_1 = \mu p_2 \;\Rightarrow\; p_2 = \rho\,p_1$$

這個做法對任意 $n$ 都成立（歸納法）。假設 $\lambda p_{n-1} = \mu p_n$，則：

$$(\lambda+\mu)\,p_n = \underbrace{\lambda p_{n-1}}_{=\,\mu p_n} + \mu p_{n+1} \;\Rightarrow\; \lambda p_n = \mu p_{n+1}$$

所以對所有 $n\ge 0$ 都有：

$$p_{n+1} = \rho\,p_n$$

這個式子就是前面說的細緻平衡。現在你不需要通量論證，直接由平衡方程逐項推出。

**步驟 3：把遞迴展開成 $p_n = \rho^n p_0$**

$$p_n = \rho\,p_{n-1} = \rho^2\,p_{n-2} = \cdots = \rho^n\,p_0$$

此時 $p_0$ 還不知道，其餘機率都以它表示。

**步驟 4：用歸一化條件解 $p_0$**

所有狀態的機率加起來必須是 $1$：

$$\sum_{n\ge 0} p_n = \sum_{n\ge 0} \rho^n p_0 = p_0 \sum_{n\ge 0}\rho^n = 1$$

等比級數在 $|\rho|<1$ 時的和是：

$$\sum_{n\ge 0}\rho^n = 1 + \rho + \rho^2 + \cdots = \frac{1}{1-\rho}$$

代入得：

$$\frac{p_0}{1-\rho} = 1 \;\Rightarrow\; p_0 = 1-\rho$$
- 各項指標 $$L=\frac{\rho}{1-\rho},\;L_q=\frac{\rho^2}{1-\rho}, \; W=\frac{1}{\mu-\lambda},\;W_q=\frac{\rho}{\mu-\lambda}$$
	- 平均顧客數$$L = E[N] = \sum np_n = (1-\rho)\sum n\rho^n=(1-\rho)\frac{\rho}{(1-\rho)^2}$$
