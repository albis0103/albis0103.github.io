以下逐一說明每個依賴的本質、內部組成與預設行為。

## 1. `web`：Spring Web MVC

**本質**：`spring-boot-starter-web` 是一個 starter（只含依賴宣告的 POM），把 Servlet 型 Web 應用所需的 library 一次拉進來。

**傳遞依賴**

- `spring-webmvc`、`spring-web`：MVC 框架本體
- `spring-boot-starter-tomcat`：內嵌 Tomcat，應用本身是可執行 jar，不需部署到外部容器
- `spring-boot-starter-json`：Jackson（`databind`、`jsr310`、`jdk8`、`parameter-names` 模組），負責 JSON 與物件互轉

**運作機制**

- 請求進入 Tomcat 後交給單一的 `DispatcherServlet`。
- `HandlerMapping` 依 URL 與 HTTP method 找到 `@RequestMapping` 方法。
- `HandlerAdapter` 負責參數綁定並呼叫該方法。
- `HttpMessageConverter`（Jackson）把回傳物件序列化成 JSON。
- 執行模型是 thread-per-request（Tomcat 執行緒池，預設最大 200）。Boot 3.2+ 且 Java 21 時，可用 `spring.threads.virtual.enabled=true` 改用 virtual threads。
- 預設埠為 8080，由 `server.port` 控制。

**注意**：它是 Servlet（阻塞式）堆疊，與 `spring-boot-starter-webflux`（Reactor Netty、非阻塞）是互斥的另一條路線。

## 2. `jdbc`：Spring JDBC

**本質**：在原生 JDBC API（`java.sql.*`）上的薄封裝，不是 ORM，沒有 entity 對映與 session 快取。

**傳遞依賴**

- `spring-jdbc`
- `HikariCP`：預設連線池

**提供的元件**

- `DataSource`：由 `DataSourceAutoConfiguration` 依 `spring.datasource.*` 建立，實作為 `HikariDataSource`。
- `JdbcTemplate`、`NamedParameterJdbcTemplate`、`JdbcClient`（Boot 3.2+）：處理連線取得、`PreparedStatement`、`ResultSet` 走訪與資源釋放。
- `DataSourceTransactionManager`：讓 `@Transactional` 在 JDBC 上生效，交易綁定到當前執行緒的連線。
- 例外轉譯：把各資料庫的 `SQLException` 轉成 `DataAccessException` 階層，例如 `DuplicateKeyException`、`DataIntegrityViolationException`。

**預設值**：Hikari `maximumPoolSize=10`，可用 `spring.datasource.hikari.*` 調整。

## 3. `mysql`：MySQL Connector/J

**本質**：Oracle 提供的 MySQL JDBC driver（Type 4，純 Java），實作 `java.sql.Driver`，在 TCP 上使用 MySQL client/server protocol。

- Maven 座標是 `com.mysql:mysql-connector-j`，取代舊的 `mysql:mysql-connector-java`。
- Driver 類別為 `com.mysql.cj.jdbc.Driver`。它透過 `ServiceLoader` 自動註冊，不需要 `Class.forName`。
- scope 是 `runtime`，編譯期不需要它。
- JDBC URL 格式：`jdbc:mysql://host:3306/db?參數`
- 常見連線參數：
    - `serverTimezone=Asia/Taipei`
    - `useSSL=true|false`
    - `allowPublicKeyRetrieval=true`：MySQL 8 預設用 `caching_sha2_password` 認證，未走 SSL 時常需要此參數。
    - `rewriteBatchedStatements=true`：批次寫入效能。

它只負責與 MySQL 通訊。連線池由 HikariCP 管理，SQL 執行由 Spring JDBC 負責。

## 4. `flyway`：資料庫版本遷移工具

**本質**：以版本化的 SQL 檔案管理 schema 演進，讓每個環境的資料庫結構可重現、可追蹤。

**核心機制**

- 腳本放在 `classpath:db/migration`。
    - 版本化腳本：`V1__init.sql`、`V2__add_index.sql`，依版本號遞增、每支只執行一次。
    - 可重複腳本：`R__view.sql`，內容 checksum 變動時重新執行。
- Flyway 在資料庫中建立 `flyway_schema_history` 表，記錄每支已執行腳本的版本、checksum、執行時間與結果。
- 啟動時比對「檔案」與「歷史表」：新版本就執行；已執行腳本的 checksum 不符就拋 `FlywayValidateException`，應用啟動失敗。
- `FlywayAutoConfiguration` 會在其他使用 `DataSource` 的 bean 之前執行 migrate。
- 資料庫專屬支援在獨立模組：MySQL 需 `flyway-mysql`（Flyway 10 起）。
- 常用設定：`spring.flyway.baseline-on-migrate=true`（對既有非空資料庫導入）、`spring.flyway.locations`。
- 限制：MySQL 的 DDL 會隱式 commit，不能 rollback。腳本中途失敗會留下部分變更，需要手動修復。`undo`功能僅付費版提供。

## 5. `actuator`：營運與監控端點

**本質**：把應用內部狀態以 HTTP（或 JMX）端點暴露，底層指標由 Micrometer 提供。

**常用端點**

|端點|內容|
|---|---|
|`/actuator/health`|彙整所有 `HealthIndicator`（資料庫、磁碟空間等）的狀態|
|`/actuator/info`|應用資訊（build、git）|
|`/actuator/metrics`|Micrometer 指標，例如 `jvm.memory.used`、`http.server.requests`、`hikaricp.connections.active`|
|`/actuator/env`、`beans`、`mappings`、`loggers`、`threaddump`|組態、bean、路由、動態調整 log level、執行緒傾印|

**行為**

- 引入 `jdbc` 後，`DataSourceHealthIndicator` 會自動註冊，健康檢查會實際對資料庫執行驗證查詢。
- HTTP 預設只開放 `health`，其他端點需用 `management.endpoints.web.exposure.include` 開啟。JMX 預設全開。
- `/actuator/health/liveness` 與 `/readiness` 是 Kubernetes probe 端點。在 K8s 環境會自動啟用，也可用 `management.endpoint.health.probes.enabled=true` 強制啟用。
- 要輸出給 Prometheus 需另加 `micrometer-registry-prometheus`，端點為 `/actuator/prometheus`。
- `env`、`heapdump` 等端點可能洩漏敏感資訊，不應無保護地對外暴露。

## 6. `testcontainers`：容器化整合測試

**本質**：Java library，透過 Docker API 在測試期間啟動「用完即丟」的真實服務容器（如 MySQL），測試結束後自動移除。

**組成**

- `org.testcontainers:testcontainers`：核心，`GenericContainer`、容器生命週期管理
- `org.testcontainers:junit-jupiter`：JUnit 5 擴充，提供 `@Testcontainers`、`@Container`
- `org.testcontainers:mysql`：`MySQLContainer`，內建 MySQL 專用的等待與連線設定。Initializr 在同時選了 `mysql` 時會一併加入。
- `spring-boot-testcontainers`（Boot 3.1+）：整合 Spring Boot，提供 `@ServiceConnection`，從容器自動產生連線資訊並覆蓋 `spring.datasource.*`。

**運作與限制**

- 每次執行會啟動 Ryuk 容器，作為清理用的 reaper。
- 容器預設綁定隨機主機埠，連線資訊須從容器物件取得，不可寫死 `3306`。
- 執行環境必須有可用的 Docker daemon，CI 也需要。
- 這是測試用依賴（scope `test`），不會進入 production 產物。
- 相較 H2 等內嵌資料庫，它跑的是真實 MySQL，因此 SQL 方言、型別與 Flyway 腳本的行為與正式環境一致，代價是啟動較慢。

## 七、六者的關係

```
HTTP 請求
  → Tomcat → DispatcherServlet (web)
    → Controller → Repository (JdbcClient / JdbcTemplate) (jdbc)
      → HikariCP 連線 → Connector/J (mysql) → MySQL

應用啟動時：Flyway (flyway) 以同一個 DataSource 先執行 migration
營運面：Actuator (actuator) 暴露 health / metrics，health 會檢查上述 DataSource
測試面：Testcontainers (testcontainers) 啟動 MySQL 容器，取代正式資料庫
```

若要我進一步展開其中某一項（例如 Flyway 腳本命名與修復流程，或 Hikari 與 Actuator 指標的對應），可以指定。