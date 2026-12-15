Java 標準函式庫（`java.sql`, `javax.sql`）定義資料庫存取 API （connector）
- JDBC API ：給**Application** 呼叫 ，有 `DriverManager`，`DataSource`，`Connection`，`Statement`
- JDBC Driver：資料庫廠商實作，把 API 呼叫 轉成資料庫通訊協定
	- ex. MySQL Connector/J, PostgreSQL JDBC Driver, Oracle ojdbc


#### 核心元件

| Object              | 用途                                                                  |
| ------------------- | ------------------------------------------------------------------- |
| `Connection`        | 與資料庫連線，管理交易（`commit`, `rollback`, `setAutoCommit`, isolation level） |
| `statement`         | 執行靜態 SQL                                                            |
| `PreparedStatement` | 參數化 SQL，用`?`站位                                                      |
| `CallableStatement` | 呼叫 stored procedure                                                 |
| `ResultSet`         | 查詢結果集                                                               |
```java
String url = "jdbc:mysql://localhost:3306/mydb";
String sql = "SELECT id, namd FROM users WHERE age > ?";

try (
	Connection conn = DriverManager.getConnection(url, "user", "pwd");
	PreparedStatement ps = conn.preparedStatement(sql)
	) 
{
	ps.setInt(1, 18);
	try (ResultSet rs = ps.execute.Query()) {
		while (rs.next())
			System.out.println(rs.getInt("id") + " " + rs.getString("name"));
	}
}
```

##### 重點注意事項

- **SQL Injection**：使用者輸入必須走 `PreparedStatement` 的參數綁定，不可字串拼接 SQL。
- **資源釋放**：`Connection`、`Statement`、`ResultSet` 都實作 `AutoCloseable`，應使用 try-with-resources。
- **連線池**：`DriverManager.getConnection` 每次都建立實體連線，成本高。正式環境應使用 `DataSource` 搭配連線池（HikariCP、Apache DBCP 等）。[[Connection Pool]]
- **交易**：預設 auto-commit 為 true。多個語句需要原子性時，要先 `setAutoCommit(false)`，再手動 `commit` 或 `rollback`。
- **批次**：`addBatch()` 與 `executeBatch()` 可減少網路往返。