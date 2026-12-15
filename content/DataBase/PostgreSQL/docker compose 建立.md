# Docker Compose 快速建立 PostgreSQL

```yaml
services:
  postgres:
    image: postgres:17            # 固定主版本，不要用 latest
    container_name: pg
    restart: unless-stopped
    environment:
      POSTGRES_USER: app
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}   # 放 .env，不要寫死
      POSTGRES_DB: appdb
    ports:
      - "127.0.0.1:5432:5432"     # 只綁本機，需要對外再改
    volumes:
      - pgdata:/var/lib/postgresql/data # Name: pg預設資料存放處
      - ./initdb:/docker-entrypoint-initdb.d:ro   # 首次初始化執行 .sql/.sh
    shm_size: 256mb               # 預設 /dev/shm 僅 64MB，平行查詢可能報錯
    command:
      - postgres
      - -c
      - shared_buffers=1GB
      - -c
      - effective_cache_size=3GB
      - -c
      - work_mem=16MB
      - -c
      - maintenance_work_mem=256MB
      - -c
      - max_wal_size=4GB
      - -c
      - random_page_cost=1.1
      - -c
      - log_min_duration_statement=500
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app -d appdb"]
      interval: 10s
      timeout: 5s
      retries: 5

volumes:
  pgdata:
```

`.env`：

```
POSTGRES_PASSWORD=change_me
```

## 必須注意的設定

- **Volume**：沒掛 volume，容器刪除後資料就消失。PG 17 以前掛 `/var/lib/postgresql/data`；PG 18 起 image 改了 `PGDATA` 的預設位置，應掛 `/var/lib/postgresql`，官方建議以此為準。
- **`POSTGRES_PASSWORD`**：必填。`POSTGRES_USER`、`POSTGRES_DB` 只在資料目錄為空的首次初始化時生效，之後改環境變數不會有作用。
- **Image tag**：固定主版本。跨主版本升級不能直接換 tag，需 `pg_upgrade` 或 dump/restore。
- **`ports`**：綁 `127.0.0.1` 避免暴露到外網。其他容器用 service name（`postgres:5432`）連線，不需要 publish port。
- **`shm_size`**：`/dev/shm` 預設 64MB，平行查詢或大型 hash 可能出現 `could not resize shared memory segment`。
- **記憶體參數**：依容器或主機實際 RAM 設定。`shared_buffers` 約 25%，`effective_cache_size` 約 50–75%。若設了容器 `mem_limit`，`PostgreSQL` 不會自動讀取，仍要手動設。
- **`healthcheck`**：讓其他服務可用 `depends_on: condition: service_healthy` 等 DB 就緒。

## 設定方式的取捨

用 `command: -c key=value` 最快，不需額外檔案。參數多時可改掛設定檔：

```yaml
    volumes:
      - ./postgresql.conf:/etc/postgresql/postgresql.conf:ro
    command: postgres -c config_file=/etc/postgresql/postgresql.conf
```

要加 `pg_stat_statements`：

```yaml
    command: >
      postgres -c shared_preload_libraries=pg_stat_statements
```

再執行 `CREATE EXTENSION pg_stat_statements;`。

## 常用指令

```bash
docker compose up -d
docker compose exec postgres psql -U app -d appdb
docker compose down        # 保留資料
docker compose down -v     # 連 volume 一起刪除
```