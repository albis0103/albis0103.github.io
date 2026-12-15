
```yml
spring:
  application:
    name: dispatch
  datasource:
    url: ${DB_URL:jdbc:mysql://localhost:3307/delivery}
    username: ${DB_USER:app}
    password: ${DB_PASSWORD:app}
    hikari:
      maximum-pool-size: ${DISPATCH_CONCURRENCY:4}   # 與運算池執行緒數相同（5.4）
  flyway:
    locations: classpath:db/migration/reference,classpath:db/migration/dispatch
  jackson:
    property-naming-strategy: SNAKE_CASE              # record 的 orderId → JSON 的 order_id

server:
  port: ${PORT:8080}
  shutdown: graceful

management:
  server:
    port: ${MANAGEMENT_PORT:8081}                     # 探針走獨立的連接器與執行緒（7.7）
  endpoint:
    health:
      probes:
        enabled: true                                 # 本機也開 /actuator/health/{liveness,readiness}
  endpoints:
    web:
      exposure:
        include: health

dispatch:
  service-name: ${SERVICE_NAME:dispatch-local}
  pod-name: ${POD_NAME:}
  concurrency: ${DISPATCH_CONCURRENCY:4}
  queue-deadline-ms: ${QUEUE_DEADLINE_MS:10000}
  allowed-origin: ${ALLOWED_ORIGIN:}
  rider-min-radius: ${RIDER_MIN_RADIUS:8}
  rider-radius: ${RIDER_RADIUS:15}
  candidates: ${CANDIDATES:5}
  alt-routes: ${ALT_ROUTES:3}
  alt-penalty: ${ALT_PENALTY:1.5}
  reliability-weight: ${RELIABILITY_WEIGHT:0.5}
```

# dispatch 服務設定與組態類別筆記

涵蓋 `application.yml`、`DispatchProperties`、`Instance`、`DispatchConfig` 四個檔案。

## 1. 整體關係

```
環境變數 ──▶ application.yml（${ENV:預設}）
                │
      ┌─────────┴──────────────┐
      ▼                        ▼
 Spring 內建設定           dispatch.* ──▶ DispatchProperties（record）
 spring.* / server.* /                      │
 management.*                  DispatchConfig 的 @Bean 方法使用
                                │
     ┌──────────────┬───────────┼──────────────────┐
     ▼              ▼           ▼                  ▼
  Clock         Instance   DispatchEngine      ComputePool
 (systemUTC)  (service, id) (cityMap, params) (concurrency, deadline, 丟棄計數)
```

## 2. 語法：`${ENV:預設}`

- 有設環境變數就用環境變數，沒有就用冒號後的預設值（取第一個冒號之後的整段）。
- `${POD_NAME:}` 的預設值是空字串。
- 規則 5 要求「可調參數走環境變數」，整份 yml 用此語法做到。
- 預設值指向本機，本機免設定即可啟動；部署時用環境變數覆蓋。
- 預設的 `app/app` 帳密只適合本機，正式環境必須用 Secret 注入。

## 3. `application.yml`

### `spring:`

|設定|值|說明|
|---|---|---|
|`application.name`|`dispatch`|應用名稱|
|`datasource.url`|`jdbc:mysql://localhost:3307/delivery`|本機 MySQL，埠 3307|
|`datasource.username/password`|`app` / `app`|本機預設帳密|
|`hikari.maximum-pool-size`|`${DISPATCH_CONCURRENCY:4}`|連線池上限，與運算池執行緒數讀同一個變數（5.4）|
|`flyway.locations`|`reference`、`dispatch`|兩個遷移腳本目錄：參考資料表、本服務自己的表|
|`jackson.property-naming-strategy`|`SNAKE_CASE`|record 的 `orderId` 對應 JSON 的 `order_id`|

### `server:`

|設定|說明|
|---|---|
|`port: ${PORT:8080}`|業務 HTTP 埠|
|`shutdown: graceful`|收到終止訊號後，先停止接收新請求，處理完進行中的請求再關閉|

### `management:`（Actuator）

|設定|說明|
|---|---|
|`server.port: ${MANAGEMENT_PORT:8081}`|監控端點走獨立連接器與執行緒（7.7）|
|`endpoint.health.probes.enabled: true`|啟用 `/actuator/health/liveness` 與 `/actuator/health/readiness`；Kubernetes 上會自動啟用，本機需明確開|
|`endpoints.web.exposure.include: health`|只暴露 `health`；`/actuator/prometheus` 到 Q8 才會開|

### `dispatch:`

|yml 屬性|預設|record 欄位|型別|用在哪裡|
|---|---|---|---|---|
|`service-name`|`dispatch-local`|`serviceName`|`String`|`Instance.service`，回應中的 `service`|
|`pod-name`|空|`podName`|`String`|`Instance.id`，回應中的 `instance_id`|
|`concurrency`|4|`concurrency`|`int`|`ComputePool` 的執行緒數；同時是 Hikari 池大小|
|`queue-deadline-ms`|10000|`queueDeadlineMs`|`long`|`ComputePool` 的佇列期限，超過就丟棄|
|`allowed-origin`|空|`allowedOrigin`|`List<String>`|CORS 允許來源，逗號分隔|
|`rider-min-radius`|8|`riderMinRadius`|`int`|→ `DispatchParams`*|
|`rider-radius`|15|`riderRadius`|`int`|→ `DispatchParams`*|
|`candidates`|5|`candidates`|`int`|→ `DispatchParams`*|
|`alt-routes`|3|`altRoutes`|`int`|→ `DispatchParams`*|
|`alt-penalty`|1.5|`altPenalty`|`double`|→ `DispatchParams`*|
|`reliability-weight`|0.5|`reliabilityWeight`|`double`|→ `DispatchParams`*|

* 這六項的歸屬已確認（打包進 `DispatchParams`，交給 `DispatchEngine`），但各自的演算法語義是從命名推測的，需看 `DispatchEngine` 才能確認。

## 4. `DispatchProperties`（綁定類別）

```java
@ConfigurationProperties("dispatch")
public record DispatchProperties(...) {
    public DispatchParams toParams() { ... }
    public Duration queueDeadline() { ... }
}
```

- **前綴 `dispatch`**：對應 yml 的 `dispatch:` 區塊。`spring.*`、`server.*`、`management.*` 由 Spring 內建處理，不經過此類別。
- **relaxed binding**：yml 的 kebab-case（`queue-deadline-ms`）自動對應 camelCase 欄位（`queueDeadlineMs`）。
- **record + 建構子綁定**：Spring Boot 用 record 的建構子綁入值，綁定後不可變。
- **`allowedOrigin` 是 `List<String>`**：`"http://a,http://b"` 自動拆成 List；預設空字串綁定後為空 List，等於未允許任何來源。
- **`toParams()`**：把六個演算法調校值打包成 `DispatchParams`。
- **`queueDeadline()`**：把毫秒 `long` 轉成 `Duration`，避免單位混淆。

## 5. `Instance`

```java
public record Instance(String service, String id)
```

- 用途：回應中的 `service` 與 `instance_id`，用來辨識是哪個實例處理了請求（可觀察自動擴縮時流量分佈）。
- `id` 的決定：
    1. `POD_NAME` 有值就用它（部署環境注入）。
    2. 未設定或空白時，用 `local-{hostname}-{pid}`。
    3. 取不到主機名稱時，hostname 以 `unknown` 代替。
- `from(...)` 是 package-private 的靜態工廠，只供 `DispatchConfig` 使用。
- 這解釋了 yml 為什麼 `pod-name` 預設為空：本機不需設定，自動產生；部署時才注入真實 Pod 名稱。

## 6. `DispatchConfig`（組裝點）

```java
@Configuration(proxyBeanMethods = false)
@EnableConfigurationProperties(DispatchProperties.class)
class DispatchConfig { ... }
```

|Bean|內容|說明|
|---|---|---|
|`Clock`|`Clock.systemUTC()`|規則 6：時間一律注入；測試以 `@TestConfiguration`換成 `Clock.fixed`|
|`Instance`|`Instance.from(props)`|見 §5|
|`DispatchEngine`|`new DispatchEngine(cityMap, props.toParams())`|以城市地圖與演算法參數建立派單引擎|
|`ComputePool`|`new ComputePool(props.concurrency(), props.queueDeadline(), abandoned::increment)`|運算池：執行緒數、佇列期限、丟棄時的回呼|

### `ComputePool` 的細節（確認了先前的推測）

- 第一個參數 `concurrency`：運算池執行緒數，與 Hikari 池大小同源。
- 第二個參數 `queueDeadline`：請求排隊超過期限、**還沒開始運算就丟棄**。
- 第三個參數 `abandoned::increment`：每丟棄一個請求就呼叫一次，讓計數器加一。
- 計數器：Micrometer `Counter`，名稱 `dispatch.requests.abandoned`，描述為「排隊超過 QUEUE_DEADLINE_MS、未運算即丟棄的請求」。
- `ComputePool` 實作 `AutoCloseable`，Spring 關閉 context 時自動呼叫 `close()`，與 `shutdown: graceful` 配合。

### 註解與標註的理解

- **`@EnableConfigurationProperties(...)`**：讓 `DispatchProperties` 成為 bean，其他 `@Bean` 方法的參數可以直接要它。
- **`proxyBeanMethods = false`**：這個類別裡的 `@Bean` 方法不互相呼叫，不需要 CGLIB 代理，關掉後啟動較快。
- **`MeterRegistry`**：有 actuator 時 Spring Boot 自動建立此 bean；`/actuator/prometheus` 到 Q8 才開。目前只註冊了計數器，尚未對外暴露。
- 類別是 package-private，只有本套件內使用。

## 7. 設計要點

### 7.1 `${ENV:預設}` 實現規則 5

可調參數全部外部化，不必重新編譯就能調整。

### 7.2 兩處讀同一個 `DISPATCH_CONCURRENCY`

- `hikari.maximum-pool-size` 與 `dispatch.concurrency` 都讀 `${DISPATCH_CONCURRENCY:4}`，所以連線池大小與運算池執行緒數必然相同。
- 對應 5.4：每個工作執行緒最多持有一條連線。池子再大是浪費，再小則執行緒會等連線。
- 池子小也讓「實例數 × 池大小」的總連線數可預估，不會超出 MySQL 的 `max_connections`。

### 7.3 探針預設不檢查 DB

- liveness 與 readiness 群組預設只含各自的狀態指標（`livenessState`、`readinessState`），不含 `db`。
- 這符合規劃書第 6 節的要求，yml 只需 `probes.enabled: true`。
- 資料庫短暫異常時，探針不會失敗，平台不會重啟實例，也不會把它從流量中摘除。
- 若有人設定 `management.endpoint.health.group.readiness.include=db`，這個前提會被破壞。
- 與探針走獨立埠 8081 是兩個不同機制：獨立埠解決「業務執行緒滿載導致探針逾時」，群組內容解決「依賴服務異常導致探針失敗」。

### 7.4 過載時的處理鏈

- 並行度有上限（`concurrency`），超出的請求在佇列等待。
- 等待超過 `queue-deadline-ms` 就丟棄且不運算，並累加 `dispatch.requests.abandoned`。
- 過期的派單結果沒有價值，快速丟棄比拉長延遲好；計數器讓丟棄量可被觀察。

### 7.5 其他

- **graceful shutdown**：縮容或滾動更新時不切斷進行中的請求；搭配 readiness 先摘流量再關閉。
- **只暴露 `health`**：縮小對外攻擊面。
- **Flyway 兩個 location**：共用的參考資料與服務專屬表的遷移腳本分開維護。
- **SNAKE_CASE 全域設定**：Java 內部維持 camelCase，API 對外維持 snake_case，不必逐欄位加 `@JsonProperty`。
- **演算法參數外部化**：半徑、候選數、懲罰與權重是調校值，可不重新編譯就做實驗。
- **`Clock` 注入**：時間可替換，測試可固定。

## 8. 環境變數

`DB_URL`、`DB_USER`、`DB_PASSWORD`、`DISPATCH_CONCURRENCY`、`PORT`、`MANAGEMENT_PORT`、`SERVICE_NAME`、`POD_NAME`、`QUEUE_DEADLINE_MS`、`ALLOWED_ORIGIN`、`RIDER_MIN_RADIUS`、`RIDER_RADIUS`、`CANDIDATES`、`ALT_ROUTES`、`ALT_PENALTY`、`RELIABILITY_WEIGHT`

## 9. 待確認

- `DispatchEngine` 與 `DispatchParams` 內部：六個演算法參數各自的語義與單位。
- `ComputePool` 內部：佇列結構、丟棄判斷的時間點、被丟棄的請求如何回應呼叫端（例如 HTTP 狀態碼）。
- `allowed-origin` 在哪裡被使用（CORS 設定類別，不在這四個檔案內）。
- 報告 5.4、7.7、規劃書第 6 節、規則 5 與規則 6 的原文。