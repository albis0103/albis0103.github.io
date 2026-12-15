蔚縣建立一組資料庫連線元件。Application 需要時從池中就用，使用完再歸還，不是關閉，節省 TCP 連線成本

##### 運作流程

1. 啟動時（或延遲到首次使用）建立最小數量的連線。
2. 應用程式呼叫 `dataSource.getConnection()`，池回傳一個閒置連線。
3. 若無閒置連線且總數未達上限，建立新連線；若已達上限，呼叫端等待，逾時則拋出例外。
4. 應用程式呼叫 `conn.close()`。池提供的是 proxy 物件，`close()` 被攔截，**實際行為是重置連線狀態並放回池中**，不會關閉實體連線。
5. 背景執行緒檢查閒置連線的有效性，並回收超過存活時間的連線。

#### 主要參數

| 參數                       | 描述                                                     |
| ------------------------ | ------------------------------------------------------ |
| `maximumPoolSize`        | 連線總數上限                                                 |
| `minimumIdle`            | 維持最小 Idle 連線數                                          |
| `connectionTimeout`      | 最長等待取得連線時間，逾時拋 `SQLTransientConnectionException`       |
| `idleTimeout`            | idle 連線被收回的時間 (when `minimumIdle` < `maximumPoolSize`) |
| `maxLifetime`            | 連線最大存活時間                                               |
| `leakDetectionThreshold` | 偵測未歸還的連線                                               |


### 常見實作

- **HikariCP**：Spring Boot 2.x 之後的預設，設計精簡、效能高。
- **Apache Commons DBCP2**、**Tomcat JDBC Pool**、**c3p0**：較早期的實作。
- 應用伺服器（Tomcat、WildFly 等）也提供容器管理的 `DataSource`。

```java
HakariConfig config = new HikariConfig();
config.setJdbcUrl("jdbc:mysql://localhost:3306/mydb");
config.setUsername("user");
config.setPassword("pwd");
config.setMaximumPoolSize(10);

HikariDataSource ds = new HikariDataSource(config);

try (
	Connection conn = ds.getConnection(); //從Pool借
	PreparedStatement ps = conn.preparedStatement(sql);
	) 
{
	// .... close() 即歸還
}
```

`DataSource` 應在應用程式生命週期內只建立一次並共用，不可每次請求都新建。

### 池大小的決定

池越大不代表吞吐量越高。資料庫端的 CPU 核心數與磁碟 I/O 是實際瓶頸，連線過多只會增加 context switch 與鎖競爭。HikariCP 文件引用的經驗公式為：

`connections = (core_count × 2) + effective_spindle_count`

這只是起點，實際大小應由負載測試決定。另外要注意：**所有應用程式實例的池大小總和**不能超過資料庫的 `max_connections`。

### 常見問題

- **連線洩漏（connection leak）**：借出後未 `close()`，池逐漸耗盡，後續請求在 `connectionTimeout` 後失敗。使用 try-with-resources 可避免。
- **連線被中途切斷**：資料庫或防火牆關閉閒置連線，池不知情。應將 `maxLifetime` 設得比對端逾時短，並確保池有驗證連線的機制（HikariCP 依 JDBC4 的 `isValid()` 檢查）。
- **交易狀態殘留**：連線歸還時，池會重置 auto-commit、isolation level 等；若手動改過狀態卻未還原，可能影響下一個使用者。
- **長交易占用連線**：交易期間連線不會歸還，池大小又固定，長交易會直接降低可用併發度。