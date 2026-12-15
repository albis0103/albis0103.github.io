是查詢優化器（Query Optimizer）為 SQL產生實體運算子樹（Physical operator tree），描述 executor 取得結果時各表存取方式、JOIN 順序與演算法、排序做法。
#### 查詢處理流程

1. Parser：語法解析，產生 parse tree。
2. Analyzer/Rewriter：語意檢查、view 展開、子查詢改寫。
3. Optimizer：產生多個候選計劃，用成本模型挑選成本最低者。
4. Executor：依計劃執行，多數引擎採 iterator（Volcano）模型，由根節點逐層向子節點拉取 tuple。

主流 RDBMS 都使用基於成本的優化器（CBO）。成本由統計資訊估算：表的列數、欄位 distinct 值數、最常見值（MCV）、直方圖、相關性等。

### 查看方式

|DBMS|預估計劃|含實際執行|
|---|---|---|
|PostgreSQL|`EXPLAIN`|`EXPLAIN (ANALYZE, BUFFERS)`|
|MySQL 8|`EXPLAIN` / `EXPLAIN FORMAT=TREE`|`EXPLAIN ANALYZE`|
|SQL Server|Estimated Execution Plan|`SET STATISTICS PROFILE ON` / Actual Plan|
|Oracle|`EXPLAIN PLAN FOR` + `DBMS_XPLAN.DISPLAY`|`DBMS_XPLAN.DISPLAY_CURSOR`|

`EXPLAIN ANALYZE` 會真的執行語句。對 `UPDATE`/`DELETE` 使用時，請包在 transaction 中再 rollback。


##### Table 存取方式
- `Seq Scan` / `Table Scan`：全表掃描
- `Index Scan` / `Seek`：索引定位回表取資料
- `Index Only Scan` / `Covering Index`：索引包含所需欄位，不回表
- `Bitmap Heap Scan`（PostgreSQL）：先合併多個索引結果，依實體頁順序讀取

##### JOIN 演算法
![](https://miro.medium.com/v2/resize:fit:1400/1*hmMO-pnq6pd-dADrj6Pggg.png)

| Algo        | Time Complexity | 作法                                         |
| ----------- | --------------- | ------------------------------------------ |
| Nested Loop | $O(N \times M)$ | 小表一一去大表裡配對，需要有索引，沒索引會很慢                    |
| Hash Join   | $O(N+M)$        | 對小表 Join Key 建立 Hash Table，大表查詢 Hash Table |
| Merge Join  | $O(N+M)$        | 兩張表依 Join Key 排序，順序配對                      |
##### Example 預估
```sql
EXPLAIN SELECT * FROM orders WHERE customer_id = 42;
```
output:
```bash
Index Scan using idx_orders_customer on orders
(cost = 0.42..8.45 rows=1 width=40)
Index cond: (customer_id=42)
```
- `Index Scan using idx_orders_customer`：**運算子**的類型與使用的 index
- `cost=0.42..8.45`：預估成本，回傳第一列的成本 .. 傳回全部列的成本
- `width=40`：每列平均 40 bytes


##### Example 實際
```SQL
EXPLAIN ANALYZE
SELECT c.name, SUM(o.amount)
FROM customers c 
JOIN orders o ON o.customer_id = c.id
WHERE o.created_at >= '2026-01-01'
GROUP BY c.name;
```
ouptut:
```bash
HashAggregate  (cost=1520.4..1535.4 rows=1500 width=40) (actual time=18.2..18.6 rows=1480 loops=1)
  Group Key: c.name
  ->  Hash Join  (cost=45.0..1390.2 rows=26000 width=36) (actual time=1.1..12.9 rows=25873 loops=1)
        Hash Cond: (o.customer_id = c.id)
        ->  Index Scan using idx_orders_created on orders o  (cost=0.43..1100.0 rows=26000 width=12) (actual time=0.03..6.2 rows=25873 loops=1)
              Index Cond: (created_at >= '2026-01-01')
        ->  Hash  (cost=27.0..27.0 rows=1500 width=36) (actual time=1.0..1.0 rows=1500 loops=1)
              ->  Seq Scan on customers c  (cost=0.0..27.0 rows=1500 width=36)
```

HashAggregate ：跟節點
- Hash Join 吃兩個子節點輸出
	- 外表
	- 內表
##### 檢查三件事
1. 掃描方式
	- 查很少的列出現 `Seq Scan`（要取大部分資料是正常的）
2. 預估（`HashAggregate (... rows= )`）與實際(`actual ... rows= `) 差距
	- 10 倍以上懷疑統計資訊不準
3. 哪個 node 時間佔最多
	- 從樹中找 actual tiime 最多那層，針對其優化