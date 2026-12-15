```yml
x-mysql: &mysql
  image: mysql:9.7
  command: ["--disable-log-bin"]
  environment:
    MYSQL_ROOT_PASSWORD: root
    MYSQL_DATABASE: delivery
    MYSQL_USER: app
    MYSQL_PASSWORD: app
  healthcheck:
    test: ["CMD", "mysqladmin", "ping", "-h", "127.0.0.1", "-uroot", "-proot"]
    interval: 5s
    timeout: 3s
    retries: 20

services:
  mysql-fixed:
    <<: *mysql
    container_name: mysql-fixed
    ports: ["3307:3306"]
    volumes: [mysql-fixed:/var/lib/mysql]
  mysql-auto:
    <<: *mysql
    container_name: mysql-auto
    ports: ["3308:3306"]
    volumes: [mysql-auto:/var/lib/mysql]
  mysql-web:
    <<: *mysql
    container_name: mysql-web
    ports: ["3309:3306"]
    volumes: [mysql-web:/var/lib/mysql]

volumes:
  mysql-fixed:
  mysql-auto:
  mysql-web:
```

## 結構

檔案分三塊：`x-mysql`（共用設定模板）、`services`（三個 MySQL 容器）、`volumes`（宣告 named volume）。

## 1. `x-mysql: &mysql`：共用模板

- `x-` 開頭的頂層 key 是 Compose 的 extension field，Compose 會忽略它，不會當成 service。
- `&mysql` 是 YAML anchor，替這段內容命名。
- 下面 service 裡的 `<<: *mysql` 是 YAML merge key，把 anchor 的內容展開到該 service。這是 YAML 語法，不是 Compose 專屬功能。
- merge 是淺層的。service 自己寫了同名 key（例如 `environment`），會整個取代模板的值，不會逐項合併。這份檔案裡三個 service 沒有覆寫模板的 key，所以不會遇到。

模板內容：

|欄位|作用|
|---|---|
|`image: mysql:9.7`|使用的映像檔與 tag|
|`command: ["--disable-log-bin"]`|傳給 `mysqld` 的啟動參數，關閉 binary log（MySQL 8.0 起預設開啟）。單機測試用不到複寫或 PITR，關掉可減少磁碟寫入|
|`MYSQL_ROOT_PASSWORD: root`|設定 root 密碼|
|`MYSQL_DATABASE: delivery`|首次初始化時建立 `delivery` 資料庫|
|`MYSQL_USER` / `MYSQL_PASSWORD`|首次初始化時建立 `app` 使用者（密碼 `app`），並授予 `delivery` 的全部權限|
|`healthcheck`|見下方|

這些 `MYSQL_*` 環境變數只在 data directory 為空時（第一次啟動）生效。之後改 compose 裡的值不會改變已存在的 volume 內的帳密。

## 2. healthcheck

```yaml
test: ["CMD", "mysqladmin", "ping", "-h", "127.0.0.1", "-uroot", "-proot"]
interval: 5s
timeout: 3s
retries: 20
```

- 每 5 秒在容器內執行一次 `mysqladmin ping`，檢查 mysqld 是否能回應。
- 單次執行超過 3 秒算失敗。
- 連續失敗 20 次，容器狀態變 `unhealthy`。這裡約有 100 秒的容許時間。
- 沒設 `start_period`，所以啟動初期的失敗也會計入 retries。
- 用 `-h 127.0.0.1` 強制走 TCP。MySQL 官方 image 初始化階段會先啟動一個只監聽 unix socket 的暫時 server，走 TCP 可避免在這個階段誤判為 healthy。
- 這個狀態讓 `docker compose ps` 顯示 `healthy`，也讓其他 service 可以用 `depends_on: condition: service_healthy` 等 DB 就緒。

## 3. 三個 service

```yaml
mysql-fixed:
  <<: *mysql
  container_name: mysql-fixed
  ports: ["3307:3306"]
  volumes: [mysql-fixed:/var/lib/mysql]
```

三者的 image、帳密、healthcheck 完全相同，只有三項不同：

|service|主機 port|容器 port|volume|
|---|---|---|---|
|mysql-fixed|3307|3306|mysql-fixed|
|mysql-auto|3308|3306|mysql-auto|
|mysql-web|3309|3306|mysql-web|

- `ports: ["主機:容器"]`：容器內都是 3306，主機端錯開才不會衝突。字串加引號是為了避免 YAML 把 `xx:yy` 解析成六十進位數字。
- `volumes: [mysql-fixed:/var/lib/mysql]`：把名為 `mysql-fixed` 的 named volume 掛到 MySQL 資料目錄，容器刪除後資料仍在。
- `container_name`：固定容器名稱。代價是同一台機器上無法 scale 這個 service，也無法同時跑第二份 compose project。

結果是三個互相獨立的 MySQL instance，各自有獨立資料。從主機連線：

```bash
mysql -h127.0.0.1 -P3307 -uapp -papp delivery   # fixed
mysql -h127.0.0.1 -P3308 -uapp -papp delivery   # auto
mysql -h127.0.0.1 -P3309 -uapp -papp delivery   # web
```

從同一個 compose network 內的其他容器連線，要用 service 名稱和容器 port，例如 `mysql-fixed:3306`，不是 3307。

## 4. 頂層 `volumes:`

```yaml
volumes:
  mysql-fixed:
  mysql-auto:
  mysql-web:
```

宣告三個 named volume，值留空代表使用預設的 local driver。service 裡引用的 volume 名稱必須在這裡宣告。實際的 volume 名稱會加上 project 前綴，例如 `<資料夾名>_mysql-fixed`。

## 常用指令

```bash
docker compose up -d       # 啟動三個 MySQL
docker compose ps          # 看 STATUS 是否 healthy
docker compose down        # 停止並移除容器，保留資料
docker compose down -v     # 連 volume 一起刪（重新初始化，MYSQL_* 才會重新生效）
```

## 注意

- 帳密是明文且很弱，只適合本機或 demo。
- `mysql:9.7` 是 Innovation 線的 tag，請確認 Docker Hub 上有這個 tag。
- 這份 compose 沒有任何應用程式 service，只提供三個資料庫。

如果你看不懂的是其中某一段（例如 anchor/merge 的展開結果），可以用 `docker compose config` 印出展開後的完整設定來對照。