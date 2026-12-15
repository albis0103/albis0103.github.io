


「依賴」= 路由需要用到的東西（例如資料庫 session）。  
「注入」= 路由自己不去建立它，而是由框架準備好，從參數傳進來。

對比一下：

```python
# 沒有依賴注入：路由自己建 session
@router.get("/orders")
def list_orders():
    session = create_session()   # 自己建
    ...
    session.close()              # 自己關

# 有依賴注入：框架幫你建、幫你傳、幫你關
@router.get("/orders")
def list_orders(session = Depends(get_session)):   # ← 這行就是注入
    ...
```

