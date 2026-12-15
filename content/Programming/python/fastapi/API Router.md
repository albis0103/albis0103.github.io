


### 為什麼需要 APIRouter？

在大型專案中，如果把所有的 API全都寫在主檔案 `main.py` 的 `app` 上，程式碼會變得龐大且混亂。

  

`APIRouter` 解決了以下問題：

  

1. **程式碼解耦（Decoupling）：** 允許你將不同功能的 API 拆分到獨立的 Python 檔案中。
    
      
    
2. **前綴與標籤統一管理（Prefix & Tags）：** 可以在路由層級統一設定 URL 路徑前綴（如 `/users`）與 API 文件標籤。
    
      
    
3. **共用依賴注入（Shared Dependencies）：** 可以在整組路由上套用相同的驗證機制（例如：整套 `/admin` 路由都需要管理員權限）。
    
      
    

### 基本使用結構

通常開發時會採取以下檔案架構：

  

Plaintext

```
my_project/
├── main.py          # 主程式入口，負責掛載各個 Router
└── routers/         # 存放各種業務邏輯路由
    ├── users.py     # 使用者相關 API
    └── items.py     # 商品相關 API
```

#### 1. 子模組定義路由 (`routers/users.py`)

在模組中使用 `APIRouter` 建立獨立的路由物件：

  

Python

```
from fastapi import APIRouter, HTTPException

# 建立獨立的 Router 物件
router = APIRouter()

@router.get("/")
async def read_users():
    return [{"username": "Rick"}, {"username": "Morty"}]

@router.get("/{user_id}")
async def read_user(user_id: int):
    if user_id < 1:
        raise HTTPException(status_code=400, detail="Invalid User ID")
    return {"user_id": user_id, "username": "Rick"}
```

#### 2. 在主程式中掛載 Router (`main.py`)

使用 `app.include_router()` 將子路由註冊到主 App 上：

  

Python

```
from fastapi import FastAPI
from routers import users, items

app = FastAPI(title="My Big App")

# 將 users 模組的 router 掛載進來
# prefix: 統一加上路徑前綴
# tags: 在 Swagger UI (/docs) 中分類顯示
app.include_router(
    users.router,
    prefix="/users",
    tags=["Users Management"]
)

# 掛載 items 模組
app.include_router(
    items.router,
    prefix="/items",
    tags=["Items"]
)

@app.get("/")
async def root():
    return {"message": "Welcome to Home Page"}
```

掛載後，原本在 `users.py` 設定的 `/` 與 `/{user_id}` 就會自動映射到實體路徑 `/users/` 與 `/users/{user_id}`。

  

### APIRouter 的進階功能

#### 1. 模組層級的權限驗證與依賴（Dependencies）

如果某個 Router 底下的所有 API 都需要驗證 Token，可以直接在 `APIRouter` 初始化時設定：

  

Python

```
from fastapi import APIRouter, Depends, Header, HTTPException

async def verify_token(x_token: str = Header(...)):
    if x_token != "fake-super-secret-token":
        raise HTTPException(status_code=400, detail="X-Token header invalid")

# 這個 router 下的所有 API 都會強制執行 verify_token
router = APIRouter(
    prefix="/admin",
    tags=["Admin Zone"],
    dependencies=[Depends(verify_token)],
    responses={404: {"description": "Not found"}}
)

@router.get("/dashboard")
async def admin_dashboard():
    return {"status": "Welcome Admin"}
```

#### 2. 多層級 Router 嵌套（Nested Routers）

`APIRouter` 本身也可以包含其他的 `APIRouter`，適合極大型的複雜系統：

Python

```
from fastapi import APIRouter

v1_router = APIRouter(prefix="/v1")
users_router = APIRouter(prefix="/users")

@users_router.get("/list")
async def list_v1_users():
    return ["user1", "user2"]

# 將 users_router 嵌入 v1_router
v1_router.include_router(users_router)

# 最終會在 main.py 中形成 /v1/users/list 路徑
```

### `FastAPI()` vs `APIRouter()`

|**比較項目**|**app = FastAPI()**|**router = APIRouter()**|
|---|---|---|
|**角色**|整個應用程式的核心與入口|局部 API 模組的分組控制器|
|**數量**|整個專案通常**只有 1 個**|可以有**多個**（按功能模組切分）|
|**伺服器執行**|傳給 Uvicorn 執行的主體 (`uvicorn main:app`)|無法直接執行，必須被 `app.include_router()`|
|**全域設定**|設定 CORS、Lifespan、Docs URL 等全域配置|設定 Prefixes、Tags、模組專用 Dependencies|