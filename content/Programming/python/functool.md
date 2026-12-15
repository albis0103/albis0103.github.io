
# Python `functools` 模組

`functools` 提供作用於「可呼叫物件」的高階函式（higher-order functions），用於函式包裝、參數綁定、快取與多載分派。

## 1. `functools.partial` / `partialmethod`

固定部分位置參數或關鍵字參數，回傳新的 callable。

```python
from functools import partial

def power(base, exp):
    return base ** exp

square = partial(power, exp=2)
square(5)  # 25
```

- `partial` 物件有 `.func`、`.args`、`.keywords` 屬性。
- `partialmethod` 用於 class 內定義 method 的部分綁定（會處理 `self`）。

## 2. `functools.wraps` / `update_wrapper`

撰寫 decorator 時，將被包裝函式的中繼資料（`__name__`、`__doc__`、`__module__`、`__qualname__`、`__annotations__`、`__dict__`）複製到 wrapper，並設定 `__wrapped__`。

```python
from functools import wraps

def timer(fn):
    @wraps(fn)
    def wrapper(*args, **kwargs):
        return fn(*args, **kwargs)
    return wrapper
```

不使用 `@wraps` 時，`fn.__name__` 會變成 `"wrapper"`，影響除錯、`inspect.signature` 與序列化。

## 3. 快取：`lru_cache` / `cache` / `cached_property`

### `lru_cache(maxsize=128, typed=False)`

- `lru_cache` 把函式的「參數 → 回傳值」存進一個 dict。之後用相同參數呼叫時，直接回傳存好的值，不再執行函式本體。
- 快取大小超過 `maxsize` 時，移除 LRU 的那一筆。
```python
from functools import lru_cache

@lru_cache(maxsize=None)
def fib(n):
    return n if n < 2 else fib(n-1) + fib(n-2)

fib.cache_info()   # CacheInfo(hits=..., misses=..., maxsize=..., currsize=...)
fib.cache_clear()
```

- 參數必須是 hashable。
- `typed=True` 時 `f(3)` 與 `f(3.0)` 分開快取。
- 對 instance method 使用時，`self` 會成為 key 的一部分，可能使實例無法被 GC。

### `cache`（3.9+）

等同 `lru_cache(maxsize=None)`，無淘汰機制，較輕量。

### `cached_property`（3.8+）

第一次存取時計算並存入實例 `__dict__`，之後直接讀取屬性。

```python
from functools import cached_property

class Dataset:
    @cached_property
    def stats(self):
        return expensive_compute()
```

- 需要實例有 `__dict__`（使用 `__slots__` 且無 `__dict__` 時不可用）。
- 非 thread-safe 的鎖定語意：3.12 起移除內部鎖，多執行緒下可能重複計算。

## 4. `functools.reduce`

對序列做左折疊（left fold）。

```python
from functools import reduce
import operator

reduce(operator.mul, [1, 2, 3, 4], 1)  # 24
```

簽章：`reduce(function, iterable[, initializer])`。空序列且無 initializer 會拋 `TypeError`。

## 5. `functools.singledispatch` / `singledispatchmethod`

依「第一個參數的型別」做函式多載。

```python
from functools import singledispatch

@singledispatch
def render(obj):
    raise NotImplementedError

@render.register
def _(obj: int):
    return f"int:{obj}"

@render.register(list)
def _(obj):
    return [render(x) for x in obj]
```

- 型別由 MRO 解析；支援以型別註記註冊（3.7+）。
- `singledispatchmethod` 用於 class 內 method（3.8+）。

## 6. `functools.total_ordering`

只需定義 `__eq__` 與 `__lt__`、`__le__`、`__gt__`、`__ge__` 其中之一，自動補齊其餘比較方法。

```python
from functools import total_ordering

@total_ordering
class Version:
    def __init__(self, n): self.n = n
    def __eq__(self, o): return self.n == o.n
    def __lt__(self, o): return self.n < o.n
```

補齊的方法由 Python 層實作，效能略低於手寫。

## 7. `functools.cmp_to_key`

將舊式比較函式 `cmp(a, b)`（回傳負/零/正）轉為 `key` 函式，供 `sorted`、`min`、`max` 使用。

```python
from functools import cmp_to_key

sorted(items, key=cmp_to_key(lambda a, b: (a > b) - (a < b)))
```

## 8. 其他

|項目|說明|
|---|---|
|`functools.reduce`|見上|
|`functools.Placeholder`（3.14+）|讓 `partial` 可預留位置參數|
|`functools.cache` 與 `lru_cache` 的 `cache_parameters()`|查詢快取設定|

## 選用對照

|需求|工具|
|---|---|
|固定部分參數|`partial`|
|寫 decorator 保留 metadata|`wraps`|
|純函式記憶化|`cache` / `lru_cache`|
|屬性延遲計算|`cached_property`|
|依型別分派|`singledispatch`|
|補齊比較運算|`total_ordering`|
|舊式 cmp 排序|`cmp_to_key`|

