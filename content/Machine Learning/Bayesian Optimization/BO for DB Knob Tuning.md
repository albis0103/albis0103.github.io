# BO for DB Knob Tuning

上層：[[Obsidian Vault/Machine Learning/Bayesian Optimization/Bayesian Optimization|Bayesian Optimization]]。

## BO 的前提在 knob tuning 都成立
![[Pasted image 20260930231103.png]]
- 每組 knob 設定需要實際跑一次 workload 才能量測 throughput 或 latency，評估昂貴。
- knob 與效能之間沒有解析關係，屬於黑箱。
- 量測結果受系統狀態影響，有雜訊。

## 主流 baseline

- **iTuned**（VLDB 2009）：GP 搭配 EI。
- **OtterTune**（SIGMOD 2017）：GP-based BO，並以歷史 workload 的資料 warm-start。
- **ResTune**：constrained BO，在滿足 SLA 限制下最佳化資源使用。

## 報告 DOT 時的切入點

若該論文有和這類方法比較，重點在於 BO 在 knob tuning 的已知瓶頸（對應 [[Obsidian Vault/Machine Learning/Bayesian Optimization/BO Variants and Limitations|BO Variants and Limitations]]）：

- knob 數量多，屬於高維問題。
- knob 含類別型與整數型。
- 需要大量實際 workload 執行，冷啟動成本高。
