
```bash
./mvnw -q -pl common compile
(cd common && java -cp target/classes demo.delivery.common.city.ReferenceSqlWriter)
```

```bash
docker compose up -d mysql-fixed && sleep 15
docker exec -i mysql-fixed mysql -uapp -papp delivery < common/src/main/resources/db/migration/reference/V1__reference_schema.sql
docker exec -i mysql-fixed mysql -uapp -papp delivery < common/src/main/resources/db/migration/reference/V2__reference_data.sql
```

- `docker exec -i mysql-fixed ...`：在名為 `mysql-fixed` 的執行中容器內執行指令。`-i` 保持 stdin 開啟，這樣才能把檔案內容傳進去。沒有加 `-t`，因為不需要終端機。
- `mysql`：要在容器內執行的程式。這行最前面其實少了 `mysql`，見下面的「注意」。
- `-uapp`：使用者 `app`。`-u` 和使用者名稱之間可以不加空格。
- `-papp`：密碼 `app`。`-p` 和密碼之間**不能**加空格，加了的話 mysql 會把後面那個詞當成資料庫名稱，並另外互動式詢問密碼。
- `delivery`：要連線並預設使用的資料庫名稱。
- `< 檔案路徑`：shell 的輸入重導向。這個 `<` 是由**本機的 shell** 處理，它讀取本機的 SQL 檔，把內容送進 `docker exec` 的 stdin，再轉給容器內的 `mysql`。所以檔案不需要存在於容器裡。
```bash
docker exec mysql-fixed mysql -uapp -papp delivery -e"
SELECT COUNT(*) edges, ROUND(SUM(is_closed)/COUNT(*),3) ratio 
FROM road_edge;
SELECT
(SELECT COUNT(*) FROM restaurant) r, 
(SELECT COUNT(*) FROM menu_item) m, 
(SELECT COUNT(*) FROM rider) rd;
SELECT grid_size, seed, JSON_LENGTH(river_path) river_points FROM city_config;
"
```

清空資料庫
```bash
docker compose down -v && docker compose up -d
```
全部測試
```bash
../mvnw verify
```
