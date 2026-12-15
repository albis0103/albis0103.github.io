# SQLAlchemy 筆記

SQLAlchemy 是 Python 的 SQL 工具包與 ORM（Object-Relational Mapper），由可獨立使用的 **Core** 與 **ORM** 兩層組成。目前主流為 2.0 系列，採 2.0 風格 API（`select()` + `Session.execute()/scalars()`、型別化的 `Mapped[]` 宣告）。

## 0. 速查

| 操作             | code                                              | return                       |
| -------------- | ------------------------------------------------- | ---------------------------- |
| 依 `pk` 取一筆     | `session.get(User, 1)`                            | 物件或 `None`（會先查 identity map） |
| 條件取一筆          | `session.scalars( select(User).where(...)).first` | 物件或`None`                    |
| 條件只取一筆，否則例外    | `session.scalars(stmt).one()`                     | 物件，0 或多筆例外                   |
| 取全部            | `session.scalars(stmt).all()`                     | 物件 list                      |
| 一次查多個欄位 / 多個實體 | `session.add(obj)`$\rightarrow$ `commit()`        |                              |
| 新增             | `session.add(obj)`$\rightarrow$ `commit()`        |                              |
| 修改             | 改屬性 $\rightarrow$ `commit()`                      |                              |
| 刪除             | `session.delete(obj)`$\rightarrow$ `commit()`     |                              |
### 最容易搞混的三件事

1. **`scalar()` 與 `scalars()`**：`scalar()`（單數）回傳**一個值**；`scalars()`（複數）回傳**一串**。對 `scalar()` 的結果再 `list(...)` 會 `TypeError`。
2. **`.first()` 回傳什麼取決於前面接誰**：`session.execute(stmt).first()` 回傳 `Row`；`session.scalars(stmt).first()` 回傳物件本身。
3. **`flush()` 與 `commit()`**：`flush()` 送出 SQL 但交易未結束；`commit()` 才永久生效（見第 5 節）。

## 1. 架構

```
Application
    │
    ├─ ORM    : DeclarativeBase、Mapped[]、Session、relationship、unit of work、identity map
    ├─ Core   : SQL Expression Language（select/insert/update/delete）、Table/MetaData、Connection
    └─ Engine : 連線池（Pool）、Dialect、DBAPI 抽象
         │
      DBAPI driver（psycopg / pymysql / sqlite3 ...）
```

|層|核心物件|職責|
|---|---|---|
|Engine|`Engine`, `Pool`, `Dialect`|建立連線、管理 connection pool、依 dialect 產生對應資料庫的 SQL|
|Core|`Table`, `MetaData`, `select()`|以 Python 表達式建構 SQL AST，編譯為參數化 SQL|
|ORM|`Session`, `DeclarativeBase`, `relationship()`|物件與列映射、變更追蹤（unit of work）、identity map、lazy/eager loading|

## 2. Engine 與連線池

```python
from sqlalchemy import create_engine

engine = create_engine(
    "postgresql+psycopg://user:pw@host:5432/db",
    pool_size=5,          # 常駐連線數
    max_overflow=10,      # 超出 pool_size 的暫時連線上限
    pool_pre_ping=True,   # 取出連線前先檢測是否存活
    echo=False,
)
```

- URL 格式：`dialect+driver://user:password@host:port/database`
- `Engine` 為 process 層級單例，不應對每個請求重建。

## 3. Core：SQL Expression Language

```python
from sqlalchemy import MetaData, Table, Column, Integer, String, select

metadata = MetaData()
users = Table(
    "users", metadata,
    Column("id", Integer, primary_key=True),
    Column("name", String(50), nullable=False),
)

stmt = select(users.c.id, users.c.name).where(users.c.name == "jason")

with engine.connect() as conn:
    for row in conn.execute(stmt):
        print(row.id, row.name)
```

所有值皆以 bind parameter 傳遞，不會產生字串拼接式的 SQL injection。

## 4. ORM（2.0 風格）

[[泛型型別標註 Mapped]]

- **Model**：對應資料庫一張 Table 的 Python 類別；欄位以 `Mapped[]` + `mapped_column()` 宣告。
- **Session**：與資料庫之間的工作區。所有查詢與寫入都經由 Session；新增／修改先記錄在 session，`commit()`才寫入資料庫。

```python
from sqlalchemy import ForeignKey, String, select
from sqlalchemy.orm import (
    DeclarativeBase, Mapped, mapped_column, relationship, Session, selectinload,
)

class Base(DeclarativeBase):
    pass

class User(Base):
    __tablename__ = "users"
    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str] = mapped_column(String(50))
    posts: Mapped[list["Post"]] = relationship(back_populates="author")

class Post(Base):
    __tablename__ = "posts"
    id: Mapped[int] = mapped_column(primary_key=True)
    title: Mapped[str] = mapped_column(String(100))
    user_id: Mapped[int] = mapped_column(ForeignKey("users.id"))
    author: Mapped["User"] = relationship(back_populates="posts")

Base.metadata.create_all(engine)

with Session(engine) as session:
    session.add(User(name="jason", posts=[Post(title="hello")]))
    session.commit()

    stmt = select(User).options(selectinload(User.posts)).where(User.name == "jason")
    user = session.scalars(stmt).one()
```

## 5. Session 的行為

- **Unit of Work**：`session.add()` 與屬性修改只記錄於 session；`flush()` 時才依相依順序產生 INSERT/UPDATE/DELETE；`commit()` 先 flush 再提交 transaction。
- **Identity Map**：同一 session 內，同一主鍵只對應一個 Python 物件。
- **Autobegin**：2.0 中 session 於首次使用時自動開啟 transaction。
- **`expire_on_commit=True`（預設）**：commit 後物件屬性標記為過期，下次存取重新查詢；detached 物件存取會拋 `DetachedInstanceError`。
- Session 非 thread-safe，應每個請求／執行緒各自建立。

## 6. 查詢結果的取得：`execute()` 與 `scalar` 系列

先 `select()`
- `select(User)`：整個實體
- `select(User, id)`：單一欄位
- `select(Post, User)`：多個實體或欄位（搭配 `join`）

`session.execute(stmt)` 回傳 `Result`，**每一列是 `Row`（tuple-like）**，即使只 select 一個 ORM 實體，外觀也是 `(<Recommendation object>,)`。`scalar` 系列用來取出每列第一欄，省去 Row 外殼。

| 方法                      | 作用                    | 無資料               | 多筆                       |
| ----------------------- | --------------------- | ----------------- | ------------------------ |
| `.scalar()`             | 第一列的第一欄               | `None`            | 取第一筆，其餘捨棄，不報錯            |
| `.scalar_one()`         | 必須恰好一筆                | 拋 `NoResultFound` | 拋 `MultipleResultsFound` |
| `.scalar_one_or_none()` | 最多一筆                  | `None`            | 拋 `MultipleResultsFound` |
| `.scalars().all()`      | 所有列的第一欄，組成 list       | 空 list            | 全部                       |
| `.first()`              | 第一列的 **Row**（非解包後的物件） | `None`            | 取第一筆，其餘捨棄                |
| `.all()`                | 所有 **Row** 組成的 list   | 空 list            | 全部                       |

捷徑：`session.scalars(stmt)` 等價於 `session.execute(stmt).scalars()`。

```python
stmt = select(Recommendation).filter_by(title="推薦書單")

raw = session.execute(stmt)   # Result，每列為 (<Recommendation>,)
item = raw.scalar()           # <Recommendation> 或 None

# 串聯寫法
item  = session.execute(stmt).scalar()
items = session.scalars(select(Recommendation)).all()
```

查詢多個實體用 `execute`
```Python
row = session.execute(select(Post, User).join(User, User.id == Post.user_id)).all()
for post, user in rows:
	...
```

##### 過濾、排序、JOIN

| 操作   | code                                                     |
| ---- | -------------------------------------------------------- |
| 等值比對 | `select(M).filter_by(is_active=True)`（只支援等號）             |
| 比較運算 | `select(M).where(M.price >= 500)`                        |
| 多條件  | `.where(a, b)`預設 AND                                     |
| OR   | `.where(or_(a, b))`（`from sqlachemy import or_）          |
| 布林比對 | `M.col.is_(None)`, `M.col.is_not(None)`                  |
| 模糊搜尋 | `select(M).where(M.title.like("%推薦%"))`                  |
| sort | `select(M).order_by(M.created_at.desc())`                |
| 限制比數 | `.limit(1)`                                              |
| JOIN | `select(Post, User).join(User, User.id == Post.user_id)` |

## 7. CRUD

**Read**

```python
# 依主鍵（最直接；找不到回傳 None；會先查 identity map）
item = session.get(Recommendation, 1)

# 條件篩選：單筆
stmt = select(Recommendation).filter_by(title="最新書單")
item = session.execute(stmt).scalar()

# 條件篩選：多筆
stmt = select(Recommendation).where(Recommendation.price > 100)
items = session.execute(stmt).scalars().all()
```

**Create**

```python
session.add(Recommendation(title="新商品"))           # 單筆
session.add_all([item1, item2])                      # 批次
session.commit()
```

**Update**：查出物件，直接改屬性，`commit()`；變更由 session 自動追蹤。

```python
item = session.get(Recommendation, 1)
if item:
    item.title = "已修改的商品名稱"
    session.commit()
```

**Delete**

```python
item = session.get(Recommendation, 1)
if item:
    session.delete(item)
    session.commit()
```


## 8. 關聯載入策略

|策略|作法|適用|
|---|---|---|
|`lazy="select"`（預設）|存取屬性時才發 SELECT|容易產生 N+1|
|`selectinload`|第二次查詢 `WHERE id IN (...)`|一對多、集合|
|`joinedload`|同一查詢 JOIN|多對一、一對一|
|`subqueryload`|子查詢|較少使用|

N+1 的處理：在查詢中以 `.options(...)` 明確指定載入策略。

## 9. 非同步

```python
from sqlalchemy.ext.asyncio import create_async_engine, AsyncSession, async_sessionmaker

engine = create_async_engine("postgresql+asyncpg://user:pw@host/db")
SessionLocal = async_sessionmaker(engine, expire_on_commit=False)

async with SessionLocal() as session:
    result = await session.execute(select(User))
```

async 模式下 lazy load 無法隱式 await，須使用 `selectinload` 等 eager loading，或設定 `expire_on_commit=False`。

## 11. Migration

SQLAlchemy 本身只提供 `create_all()`，不處理 schema 演進。版本化 migration 搭配 **Alembic**（同作者維護），可由 model metadata autogenerate 差異。

## 12. 與 Raw SQL 混用

```python
from sqlalchemy import text
session.execute(text("SELECT * FROM users WHERE id = :id"), {"id": 1})
```

---

# PRAGMA（SQLite）

`PRAGMA` 是 **SQLite 專有指令**，用來查詢或修改 SQLite 引擎的內部設定。非標準 SQL，PostgreSQL、MySQL 無此語法。

```sql
PRAGMA foreign_keys = ON;   -- 設定
PRAGMA foreign_keys;        -- 查詢目前值
```

## 為什麼會遇到

SQLite 的**外鍵約束預設關閉**。未開啟時，model 中的 `ForeignKey("users.id")` 不會被檢查，可插入指向不存在列的 `user_id`，`ON DELETE CASCADE` 也不會生效。

## 作用範圍：每條連線

`foreign_keys` 是 **per-connection** 設定，不寫入資料庫檔案，每條新連線都須重設。SQLAlchemy 透過監聽 `connect` 事件（pool 建立新 DBAPI 連線時觸發）處理：

```python
from sqlalchemy import create_engine, event

engine = create_engine("sqlite:///app.db")

@event.listens_for(engine, "connect")
def set_sqlite_pragma(dbapi_connection, connection_record):
    cursor = dbapi_connection.cursor()
    cursor.execute("PRAGMA foreign_keys=ON")
    cursor.close()
```

## 常用 PRAGMA

|PRAGMA|作用|持久性|
|---|---|---|
|`foreign_keys = ON`|啟用外鍵約束|每連線|
|`journal_mode = WAL`|Write-Ahead Logging，讀寫可並行|寫入資料庫檔案，持久|
|`synchronous = NORMAL`|降低 fsync 頻率，配合 WAL 提升寫入效能|每連線|
|`busy_timeout = 5000`|遇鎖最多等 5000 ms，而非立刻拋 `database is locked`|每連線|
|`cache_size = -64000`|頁面快取大小（負值單位為 KiB，約 64 MB）|每連線|
|`table_info(users)`|查詢表的欄位定義|查詢用|
|`index_list(users)`|查詢表的索引|查詢用|
|`foreign_key_list(posts)`|查詢表的外鍵|查詢用|

## 常見設定組合

```python
@event.listens_for(engine, "connect")
def set_sqlite_pragma(dbapi_connection, connection_record):
    cursor = dbapi_connection.cursor()
    cursor.execute("PRAGMA foreign_keys=ON")
    cursor.execute("PRAGMA journal_mode=WAL")
    cursor.execute("PRAGMA synchronous=NORMAL")
    cursor.execute("PRAGMA busy_timeout=5000")
    cursor.close()
```

## pysqlite 的交易處理問題

Python 內建 `sqlite3`（pysqlite）預設不會在正確時機發出 `BEGIN`，導致 SAVEPOINT 與部分隔離行為不可靠。SQLAlchemy 文件的解法：關閉 pysqlite 自動管理交易，改由 SQLAlchemy 發出 `BEGIN`。

```python
@event.listens_for(engine, "connect")
def do_connect(dbapi_connection, connection_record):
    dbapi_connection.isolation_level = None      # 停用 pysqlite 自己的 BEGIN 處理

@event.listens_for(engine, "begin")
def do_begin(conn):
    conn.exec_driver_sql("BEGIN")
```

## 直接執行 PRAGMA 查詢

```python
from sqlalchemy import text

with engine.connect() as conn:
    print(conn.execute(text("PRAGMA foreign_keys")).scalar())   # 0 或 1
    print(conn.execute(text("PRAGMA table_info(users)")).all())
```

## 摘要

`PRAGMA` 是 SQLite 的引擎設定指令。SQLAlchemy 中最重要的用途是啟用外鍵約束（`foreign_keys=ON`）；因為是 per-connection 設定，須透過 `connect` 事件在每條新連線上執行。其他常用的有 WAL 模式與 `busy_timeout`，用於改善併發與鎖定行為。