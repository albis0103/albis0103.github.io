
Jackson 是 Java 生態系中最主流的 JSON 序列化／反序列化函式庫，也是 Spring Boot 預設的 JSON 實作（`spring-boot-starter-web` 內建 `jackson-databind`）。它也支援 XML、YAML、CSV、Protobuf、CBOR 等格式，只需換用對應的 `dataformat` 模組。

## 模組架構

|模組|職責|
|---|---|
|`jackson-core`|Streaming API：`JsonParser`、`JsonGenerator`，token 層級的低階讀寫|
|`jackson-annotations`|註解定義（`@JsonProperty` 等），與 core／databind 無依賴|
|`jackson-databind`|`ObjectMapper`、Data Binding（POJO ↔ JSON）、Tree Model（`JsonNode`）|
|`jackson-datatype-jsr310`|`java.time`（`LocalDateTime`、`Instant` 等）支援|
|`jackson-module-kotlin`、`-parameter-names` 等|語言／功能擴充|

## 三種處理模型

1. **Streaming API**：事件驅動、記憶體佔用最低、效能最高，適合大型檔案。
2. **Data Binding**：直接映射 POJO／Record／Collection。
3. **Tree Model**：解析成 `JsonNode` 樹，適合 schema 不固定或只取部分欄位。

## 基本用法

```java
ObjectMapper mapper = new ObjectMapper()
	.registerModule(new JavaTimeModule())
	.disable(SerializationFeature.WRITE_DATES_AS_TIMESTAMPS)
	.disable(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES);
	
// 序列化
String json = mapper.writeValueAsString(user);
// 反序列化
User user = mapper.readValue(json, User.class);

// 泛型，又用 TypeReference, 避免 type erasure
List<User> usrs = mapper.readValue(
	json, new TypeReference<List<User>>() {}
);

// Tree Model
JsonNode root = mapper.readTree(json);
String name = root.path("user").path("name").asText();

```

`ObjectMapper` 在設定完成後是 thread-safe 的，應建立單例重複使用（建構成本高，內部有 serializer／deserializer cache）。

## 常用註解

```java
public class User {
    @JsonProperty("user_name")           // 欄位名稱映射
    private String userName;

    @JsonIgnore                          // 排除
    private String password;

    @JsonFormat(pattern = "yyyy-MM-dd HH:mm:ss")
    private LocalDateTime createdAt;

    @JsonInclude(JsonInclude.Include.NON_NULL)  // 忽略 null
    private String nickname;

    @JsonAlias({"mail", "e_mail"})       // 反序列化接受多個名稱
    private String email;
}
```

其他常見註解：

- `@JsonIgnoreProperties(ignoreUnknown = true)`：忽略未知欄位。
- `@JsonCreator`：指定反序列化用的建構子／工廠方法（不可變物件）。
- `@JsonTypeInfo` / `@JsonSubTypes`：多型序列化。
- `@JsonSerialize` / `@JsonDeserialize`：指定自訂 serializer／deserializer。
- `@JsonView`：依 view 決定輸出欄位。
- `@JsonAnyGetter` / `@JsonAnySetter`：處理動態欄位。

#### Jackson PropertyNamingStrategy

`PropertyNamingStrategy`（2.12 起建議使用子類別 `PropertyNamingStrategies`）定義 Java 屬性名稱與 JSON 欄位名稱之間的轉換規則。它在 **序列化與反序列化兩個方向都生效**，因此一次設定即可處理 `userName` ↔ `user_name`，不必逐欄位標註 `@JsonProperty`。

##### 內建策略（`PropertyNamingStrategies`）

以 Java 屬性 `userFirstName` 為例：

|常數|輸出|
|---|---|
|`LOWER_CAMEL_CASE`（預設）|`userFirstName`|
|`UPPER_CAMEL_CASE`|`UserFirstName`|
|`SNAKE_CASE`|`user_first_name`|
|`UPPER_SNAKE_CASE`（2.13+）|`USER_FIRST_NAME`|
|`LOWER_CASE`|`userfirstname`|
|`KEBAB_CASE`|`user-first-name`|
|`LOWER_DOT_CASE`（2.10+）|`user.first.name`|

## 自訂序列化

```java
public class MoneySerializer extends JsonSerializer<BigDecimal> {
    @Override
    public void serialize(BigDecimal v, JsonGenerator g, SerializerProvider p) throws IOException {
        g.writeString(v.setScale(2, RoundingMode.HALF_UP).toPlainString());
    }
}

@JsonSerialize(using = MoneySerializer.class)
private BigDecimal amount;
```

## Java Record 與不可變物件

Jackson 2.12+ 原生支援 Record：

```java
public record UserDto(String name, int age) {}
mapper.readValue("{\"name\":\"A\",\"age\":20}", UserDto.class);
```

一般 class 若使用建構子注入，需 `@JsonCreator` + `@JsonProperty`，或註冊 `jackson-module-parameter-names` 並以 `-parameters` 編譯。

## 實務注意事項

- **`LocalDateTime` 報錯**：未註冊 `JavaTimeModule`。Spring Boot 會自動註冊，純 Java 專案需手動。
- **`FAIL_ON_UNKNOWN_PROPERTIES` 預設為 true**：JSON 含未知欄位會拋 `UnrecognizedPropertyException`，Spring Boot 預設已關閉。
- **循環參照**：雙向關聯會造成 `StackOverflowError`，用 `@JsonManagedReference`／`@JsonBackReference` 或 `@JsonIdentityInfo`。
- **多型反序列化的安全風險**：`enableDefaultTyping()` 與 `@JsonTypeInfo(use = Id.CLASS)` 接受不受信任輸入時，會導致反序列化 gadget 攻擊（歷來大量 CVE）。應改用 `activateDefaultTyping` 搭配 `PolymorphicTypeValidator` 白名單，或用 `Id.NAME` + `@JsonSubTypes`。這與你做資安相關工作尤其相關。
- **效能**：重用 `ObjectMapper`／`ObjectReader`／`ObjectWriter`；大檔案用 Streaming；考慮 `jackson-module-afterburner`（JDK 8–）或 Blackbird（JDK 11+）。

## 與其他函式庫比較

- **Gson**：API 較簡單，但功能與效能通常不及 Jackson，維護趨於穩定而非積極開發。
- **Fastjson**：效能佳，但歷史上有嚴重反序列化漏洞，資安上需審慎評估。
- **JSON-B（Jakarta JSON Binding）**：標準規範，實作有 Yasson、Johnzon，生態遠小於 Jackson。

需要的話，我可以針對某個面向展開：Spring Boot 的設定（`Jackson2ObjectMapperBuilder`、`application.yml`）、多型處理、自訂 Module，或反序列化漏洞的機制。