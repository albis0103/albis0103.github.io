`fastapi.state`（也就是 `app.state`）是 FastAPI（基於 Starlette）提供的一個**全局狀態儲存空間**。它是一個物件，允許你在應用程式的生命週期內，隨意附加自定義的屬性

  

它主要的設計目的是：**避免使用全域變數（Global Variables），並讓跨請求 shared 資源的生命週期管理變得更加乾淨、安全。**

  

### 主要特點與用途

1. **資源共享與生命週期管理（Lifespan）** 最常見的用法是在應用程式啟動時建立昂貴的資源（例如：Asyncpg 連線池、Redis 連線、機器學習模型），並將其掛載到 `app.state`。在應用程式關閉時，再從 `app.state` 取得該資源並優雅地關閉（Clean shutdown）。
    
      
    
2. **在 Request 中存取** 在各個 API 路由處理函數（Route Handler）或中間件（Middleware）中，可以透過 `request.app.state` 來存取這些全局資源。
    
      
    
3. **型別提示與 Attribute 存取**`app.state` 允許你直接用點號（`app.state.key = value`）的方式存取屬性。
    
      
    

### 基本使用範例

#### 1. 結合 `lifespan` 進行資源初始化與釋放（推薦做法）

在 FastAPI 現代版本中，建議搭配 `lifespan` context manager 來管理 `app.state`：

  


```python
from contextlib import asynccontextmanager
from fastapi import FastAPI, Request
import httpx

@asynccontextmanager
async def lifespan(app: FastAPI):
    # 【啟動時】建立全局共享的 HTTP Async Client
    app.state.http_client = httpx.AsyncClient()
    app.state.db_connection_string = "postgresql://user:pass@localhost/dbname"
    print("Application setup complete.")
    
    yield  # 應用程式持續運作...

    # 【關閉時】乾淨地釋放資源
    await app.state.http_client.aclose()
    print("Application teardown complete.")

app = FastAPI(lifespan=lifespan)

@app.get("/items")
async def read_items(request: Request):
    # 透過 request.app.state 存取 shared 資源
    client: httpx.AsyncClient = request.app.state.http_client
    response = await client.get("https://api.github.com")
    return {"status": response.status_code}
```

#### 2. 在 Dependency Injection（依賴注入）中使用

你可以建立一個 Dependency 函數，從 `request.app.state` 提取物件，保持 API 函數的職責分離與好測試性：

  

Python

```python
from fastapi import Depends, FastAPI, Request
import httpx

app = FastAPI() #假設已在 lifespan 中初始化
app.state.http_client

def get_http_client(request: Request) -> httpx.AsyncClient:
    return request.app.state.http_client

@app.get("/github-status")
async def github_status(client: httpx.AsyncClient = Depends(get_http_client)):
    # 依賴注入：乾淨地透過 Dependency 獲取客戶端
    res = await client.get("https://api.github.com")
    return res.json()
```

### `app.state` vs 全域變數

|**比較項目**|**app.state**|**全域變數 (global_var = ...)**|
|---|---|---|
|**生命週期**|與特定的 `FastAPI()` app 實例綁定|與 Python 直譯器/模組生命週期綁定|
|**多 App / 測試支援**|容易進行單元測試（可以在測試中替換 `app.state`）|測試間容易相互干擾，全域狀態難以清理|
|**存取路徑**|顯式地透過 `request.app.state` 取得|需 import 該模組或使用 `global` 關鍵字|

### 注意事項與最佳實踐

- **避免存放 Request 級別的狀態**：`app.state` 是 **App 全局共享** 的。如果你需要儲存「特定一次 HTTP Request 相關」的資料（例如目前登入的使用者資訊、請求追蹤 ID），應該使用 `request.state`，而非 `app.state`。
    
      
    
- **併發安全（Concurrency）**：放在 `app.state` 中的物件會被所有併發的 Request 同時存取。請確保放入的物件是執行緒安全（Thread-safe）或非同步安全（Async-safe）的（如 `httpx.AsyncClient` 或 asyncpg connection pool）。