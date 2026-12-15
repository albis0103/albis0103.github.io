```java
package demo.delivery.common.city;  
  
/*  
 * 格狀城市路網與參考資料。建立後不可變，可跨執行緒共用。 * * <p>圖結構：size × size 個路口（節點），相鄰路口之間為無向邊，共 2·size·(size-1) 條。 * 全部以整數索引、平行陣列儲存，不使用物件圖。 * * <p>節點編號：{@code node = y * size + x}。 * 方向常數：EAST=0, SOUTH=1, WEST=2, NORTH=3（y 向下遞增）。 * * <p>邊編號（(x,y) 為座標較小的一端）： * <ul> *   <li>水平邊 (x,y)-(x+1,y)：{@code y*(size-1) + x}</li> *   <li>垂直邊 (x,y)-(x,y+1)：{@code size*(size-1) + x*(size-1) + y}</li> * </ul> * 邊 id 不分方向，兩端以任意順序傳入皆得到同一個 id。 * * <p>邊屬性（以邊 id 為索引）：baseSeconds（基本通行秒數）、closed（是否封閉）、 * arterial（是否為主幹道）。 * * <p>建構方式：只能透過 {@link Builder} 建立；{@code build()} 會檢查所有邊皆已定義。 * 注意：邊屬性陣列與 Builder 共用參照，build() 之後不應再使用同一個 Builder。 * * <p>參考資料：restaurants、menuItem、riders 依 id 排序，確保順序固定、結果可重現。 * 地址對應路口由 {@link #nodeForAddress(String)} 以 SHA-256 決定，相同地址永遠得到同一路口。 */  
import java.nio.ByteBuffer;  
import java.nio.charset.StandardCharsets;  
import java.security.MessageDigest;  
import java.security.NoSuchAlgorithmException;  
import java.util.ArrayList;  
import java.util.Comparator;  
import java.util.HashMap;  
import java.util.List;  
import java.util.Map;  
  
/** 格狀城市路網與參考資料。建立後不可變，可跨執行緒共用。 */  
public final class CityMap {  
  
    public static final int EAST = 0, SOUTH = 1, WEST = 2, NORTH = 3;  
    static final int[] DX = {1, 0, -1, 0};  
    static final int[] DY = {0, 1, 0, -1};  
  
    private final int size;  
    private final long seed;  
    private final int[] baseSeconds;  
    private final boolean[] closed;  
    private final boolean[] arterial;  
    private final int[] adjEdge; // node*4+dir -> edge id；-1 表示超出邊界  
    private final List<double[]> riverPath;  
    private final List<Restaurant> restaurants;  
    private final Map<String, Restaurant> restaurantById = new HashMap<>();  
    private final Map<String, MenuItem> menuItemById = new HashMap<>();  
    private final List<Rider> riders;  
  
    private CityMap(Builder b) {  
        this.size = b.size;  
        this.seed = b.seed;  
        this.baseSeconds = b.baseSeconds;  
        this.closed = b.closed;  
        this.arterial = b.arterial;  
        this.riverPath = List.copyOf(b.riverPath);  
  
        int nodes = size * size;  
        this.adjEdge = new int[nodes * 4];  
        for (int node = 0; node < nodes; node++) {  
            int x = node % size, y = node / size;  
            for (int d = 0; d < 4; d++) {  
                int nx = x + DX[d], ny = y + DY[d];  
                adjEdge[node * 4 + d] = inside(nx, ny) ? directedEdgeId(size, x, y, nx, ny) : -1;  
            }  
        }  
  
        this.restaurants = b.restaurants.stream()  
                .map(r -> new Restaurant(r.id(), r.name(), r.nodeX(), r.nodeY(),  
                        r.menu().stream().sorted(Comparator.comparing(MenuItem::id)).toList()))  
                .sorted(Comparator.comparing(Restaurant::id))  
                .toList();  
        for (Restaurant r : restaurants) {  
            restaurantById.put(r.id(), r);  
            for (MenuItem m : r.menu()) menuItemById.put(m.id(), m);  
        }  
        this.riders = b.riders.stream().sorted(Comparator.comparing(Rider::id)).toList();  
    }  
  
    // ---- 邊編號（靜態，供產生器在建立 CityMap 前使用） ----  
  
    public static int edgeCount(int size) {  
        return 2 * size * (size - 1);  
    }  
  
    /** 已正規化的邊：(ax,ay) 為字典序較小的一端。 */  
    static int edgeId(int size, int ax, int ay, int bx, int by) {  
        if (ay == by && bx == ax + 1 && ax >= 0 && bx < size && ay >= 0 && ay < size) {  
            return ay * (size - 1) + ax;  
        }  
        if (ax == bx && by == ay + 1 && ay >= 0 && by < size && ax >= 0 && ax < size) {  
            return size * (size - 1) + ax * (size - 1) + ay;  
        }  
        throw new IllegalArgumentException(  
                "not a normalized grid edge: (" + ax + "," + ay + ")-(" + bx + "," + by + ")");  
    }  
  
    private static int directedEdgeId(int size, int x, int y, int nx, int ny) {  
        return (nx > x || ny > y) ? edgeId(size, x, y, nx, ny) : edgeId(size, nx, ny, x, y);  
    }  
  
    static boolean isConnected(int size, boolean[] closed) {  
        int nodes = size * size;  
        boolean[] seen = new boolean[nodes];  
        int[] queue = new int[nodes];  
        int head = 0, tail = 0;  
        queue[tail++] = 0;  
        seen[0] = true;  
        while (head < tail) {  
            int n = queue[head++];  
            int x = n % size, y = n / size;  
            for (int d = 0; d < 4; d++) {  
                int nx = x + DX[d], ny = y + DY[d];  
                if (nx < 0 || ny < 0 || nx >= size || ny >= size) continue;  
                if (closed[directedEdgeId(size, x, y, nx, ny)]) continue;  
                int m = ny * size + nx;  
                if (!seen[m]) {  
                    seen[m] = true;  
                    queue[tail++] = m;  
                }  
            }  
        }  
        return tail == nodes;  
    }  
  
    // ---- 節點與邊 ----  
  
    public int size() { return size; }  
    public long seed() { return seed; }  
    public int nodeCount() { return size * size; }  
    public int edgeCount() { return edgeCount(size); }  
    public int node(int x, int y) { return y * size + x; }  
    public int x(int node) { return node % size; }  
    public int y(int node) { return node / size; }  
    public boolean inside(int x, int y) { return x >= 0 && y >= 0 && x < size && y < size; }  
  
    /** 任意順序的兩個相鄰路口。 */  
    public int edgeId(int ax, int ay, int bx, int by) {  
        return directedEdgeId(size, ax, ay, bx, by);  
    }  
  
    /** 從 node 往 dir 的邊；超出邊界為 -1（封閉與否另以 isClosed 判斷）。 */  
    public int edgeAt(int node, int dir) { return adjEdge[node * 4 + dir]; }  
  
    /** 僅在 edgeAt(node, dir) != -1 時有意義。 */  
    public int neighbor(int node, int dir) { return node + DX[dir] + DY[dir] * size; }  
  
    public int edgeA(int e) {  
        int h = size * (size - 1);  
        if (e < h) return node(e % (size - 1), e / (size - 1));  
        int v = e - h;  
        return node(v / (size - 1), v % (size - 1));  
    }  
  
    public int edgeB(int e) {  
        return e < size * (size - 1) ? edgeA(e) + 1 : edgeA(e) + size;  
    }  
  
    public int baseSeconds(int e) { return baseSeconds[e]; }  
    public boolean isClosed(int e) { return closed[e]; }  
    public boolean isArterial(int e) { return arterial[e]; }  
  
    public int closedCount() {  
        int c = 0;  
        for (boolean b : closed) if (b) c++;  
        return c;  
    }  
  
    public boolean isConnected() { return isConnected(size, closed); }  
  
    /** 河流折線 [x, y]，x = 0..size-1。 */  
    public List<double[]> riverPath() {  
        return riverPath.stream().map(double[]::clone).toList();  
    }  
  
    /** 相同地址永遠對應同一個路口：SHA-256 前 8 bytes 取模。 */  
    public int nodeForAddress(String address) {  
        try {  
            byte[] h = MessageDigest.getInstance("SHA-256")  
                    .digest(address.strip().getBytes(StandardCharsets.UTF_8));  
            return (int) Math.floorMod(ByteBuffer.wrap(h).getLong(), (long) nodeCount());  
        } catch (NoSuchAlgorithmException e) {  
            throw new IllegalStateException(e);  
        }  
    }  
  
    // ---- 參考資料 ----  
  
    public List<Restaurant> restaurants() { return restaurants; }  
    public Restaurant restaurant(String id) { return restaurantById.get(id); }  
    public MenuItem menuItem(String id) { return menuItemById.get(id); }  
    public List<Rider> riders() { return riders; }  
  
    public static final class Builder {  
        private final int size;  
        private final long seed;  
        private final int[] baseSeconds;  
        private final boolean[] closed;  
        private final boolean[] arterial;  
        private final boolean[] defined;  
        private final List<double[]> riverPath = new ArrayList<>();  
        private final List<Restaurant> restaurants = new ArrayList<>();  
        private final List<Rider> riders = new ArrayList<>();  
  
        public Builder(int size, long seed) {  
            if (size < 2) throw new IllegalArgumentException("size must be >= 2: " + size);  
            this.size = size;  
            this.seed = seed;  
            int edges = edgeCount(size);  
            this.baseSeconds = new int[edges];  
            this.closed = new boolean[edges];  
            this.arterial = new boolean[edges];  
            this.defined = new boolean[edges];  
        }  
  
        public Builder edge(int ax, int ay, int bx, int by, int baseSeconds, boolean closed, boolean arterial) {  
            int e = edgeId(size, ax, ay, bx, by);  
            if (defined[e]) throw new IllegalArgumentException("duplicate edge " + e);  
            if (baseSeconds <= 0) throw new IllegalArgumentException("baseSeconds must be > 0");  
            this.defined[e] = true;  
            this.baseSeconds[e] = baseSeconds;  
            this.closed[e] = closed;  
            this.arterial[e] = arterial;  
            return this;  
        }  
  
        public Builder riverPoint(double x, double y) {  
            riverPath.add(new double[] {x, y});  
            return this;  
        }  
  
        public Builder restaurant(Restaurant r) {  
            if (r.nodeX() < 0 || r.nodeY() < 0 || r.nodeX() >= size || r.nodeY() >= size) {  
                throw new IllegalArgumentException("restaurant outside grid: " + r.id());  
            }  
            restaurants.add(r);  
            return this;  
        }  
  
        public Builder rider(Rider r) {  
            riders.add(r);  
            return this;  
        }  
  
        public CityMap build() {  
            for (int e = 0; e < defined.length; e++) {  
                if (!defined[e]) throw new IllegalStateException("edge " + e + " not defined");  
            }  
            return new CityMap(this);  
        }  
    }  
}
```


這個類別 `CityMap` 是一個 N×N 格狀城市路網的不可變資料結構，同時存放餐廳、菜單、騎手等參考資料。它要解決兩個問題：把二維座標和邊壓成整數索引，以便用陣列存取；以及用 Builder 保證建好的物件完整、不再改動。

## 1. 節點編號

```
node = y * size + x        // x(node) = node % size, y(node) = node / size
```

方向常數 `EAST=0, SOUTH=1, WEST=2, NORTH=3` 搭配 `DX = {1,0,-1,0}`、`DY = {0,1,0,-1}`。y 往下增加，所以 SOUTH 是 `dy=+1`。

## 2. 邊編號（最核心的部分）

相鄰兩個路口之間的道路是無向邊，每條邊有一個唯一的 id，共 `2·size·(size-1)` 條。編號分成兩段：

|類型|端點|id|
|---|---|---|
|水平邊|(x,y)–(x+1,y)|`y*(size-1) + x`|
|垂直邊|(x,y)–(x,y+1)|`size*(size-1) + x*(size-1) + y`|

以 `size=3` 為例，水平邊佔 id 0–5，垂直邊佔 id 6–11。邊 (1,0)–(1,1) 的 id 是 `6 + 1*2 + 0 = 8`。

- `edgeId(size, ax, ay, bx, by)` 是靜態版，要求 (a) 是座標較小的一端，否則丟 `IllegalArgumentException`。
- `directedEdgeId` 先比較兩端大小，必要時交換再呼叫 `edgeId`，所以傳入任意順序都會得到同一個 id。名字裡的 "directed" 容易誤導，它的結果其實是無向的。
- 實例方法 `edgeId(ax, ay, bx, by)` 就是對外公開的 `directedEdgeId`。
- `edgeA(e)` 和 `edgeB(e)` 是反向運算，由 id 還原兩個端點：
    - 若 `e < size*(size-1)`，是水平邊，`edgeB = edgeA + 1`。
    - 否則是垂直邊，`edgeB = edgeA + size`。

## 3. 鄰接表 `adjEdge`

建構子預先算好 `adjEdge[node*4 + dir]`，也就是「從 node 往 dir 方向走會經過哪條邊」。超出邊界時存 `-1`。

- `edgeAt(node, dir)` 直接查表，O(1)。
- `neighbor(node, dir)` 回傳 `node + DX[dir] + DY[dir]*size`，只有在 `edgeAt != -1` 時才有意義。

最短路徑搜尋（Dijkstra 之類）會頻繁呼叫這兩個方法，所以預先算表可以省掉重複的邊界判斷和編號計算。

## 4. 邊的屬性

三個平行陣列都以邊 id 為索引：

- `baseSeconds[e]`：通過這條邊的基本秒數
- `closed[e]`：是否封閉（施工、封路）
- `arterial[e]`：是否為主幹道

## 5. `isConnected`：連通性檢查

從節點 0 做 BFS，只走未封閉的邊。`queue` 是以陣列實作的佇列，`head` 是讀取位置，`tail` 是寫入位置。結束時 `tail == nodes` 代表所有路口都被走到。

用途是確認封路之後城市沒有被切成互相到不了的區塊，產生器隨機封路時會用到。

## 6. `nodeForAddress`：地址轉路口

1. 對地址字串（先 `strip()`）做 SHA-256。
2. `ByteBuffer.wrap(h).getLong()` 取前 8 bytes 當作 long，可能為負。
3. `Math.floorMod(..., nodeCount)` 取模，保證結果落在 `0..nodeCount-1`。

相同地址永遠對應同一個路口，不需要儲存地址表。

## 7. Builder 與不可變性

- `CityMap` 的建構子是 `private`，只能經由 `Builder.build()` 建立。
- `Builder.edge(...)` 檢查邊不能重複定義，`baseSeconds` 必須大於 0。
- `build()` 檢查每一條邊都已定義（`defined[]`），否則丟 `IllegalStateException`。這樣能避免出現「忘了設定某條邊，預設秒數為 0」的地圖。
- 餐廳、菜單、騎手在建構時依 id 排序，用 `toList()` 產生不可變 List，並建立 `restaurantById`、`menuItemById` 這兩個 HashMap 供查詢。排序的目的是讓輸出順序固定，結果可重現。
- `riverPath()` 回傳時 clone 每個 `double[]`，避免外部改到內部資料。

有一個小細節：`baseSeconds`、`closed`、`arterial` 三個陣列是直接把 Builder 的陣列參照拿來用，沒有複製。如果 `build()` 之後還繼續用同一個 Builder 呼叫 `edge()`，已建好的 `CityMap` 內容會被改到，嚴格來說它的不可變性只在「Builder 建完即丟」的前提下成立。

---

如果你想先理解整體用途，可以先看第 2 節的編號公式和第 3 節的鄰接表，其他部分都是建立在這兩者之上。有哪一段還是不清楚，告訴我行號，我可以逐行拆解。