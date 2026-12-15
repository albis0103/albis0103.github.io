`volatile` 與 `synchronized` 是 Java 並行機制中的兩種不同工具，差別在於保證的語意範圍。

## 核心差異

|面向|`volatile`|`synchronized`|
|---|---|---|
|作用對象|變數（field）|程式碼區塊 / 方法（以 monitor 為單位）|
|可見性（visibility）|保證|保證|
|有序性（ordering）|保證（禁止特定重排序）|保證|
|原子性（atomicity）|僅保證單一變數的讀或寫本身（含 long/double 的 64-bit 寫入）|保證整個臨界區（critical section）互斥執行|
|互斥（mutual exclusion）|無|有|
|阻塞|不會阻塞執行緒|競爭時會阻塞（monitor contention）|
|作用範圍|只能修飾 field|可修飾 method 或 block，需指定 lock 物件|

## JMM 層面的語意

兩者都建立 happens-before 關係：

- `volatile`：對 volatile 變數的**寫入** happens-before 後續對**同一變數**的讀取。寫入時 flush 到主記憶體，讀取時從主記憶體重新載入；並插入 memory barrier 禁止指令重排序（寫入前的操作不會被排到寫入之後，讀取後的操作不會被排到讀取之前）。
- `synchronized`：對同一 monitor 的 **unlock** happens-before 後續對該 monitor 的 **lock**。進入區塊時使 working memory 失效並重新讀取，離開區塊時將修改寫回主記憶體。

## 關鍵限制：volatile 不保證複合操作的原子性

```java
volatile int count = 0;

void inc() {
    count++; // 非原子：read → add → write 三步驟
}
```

`count++` 由 read、modify、write 組成。兩個執行緒可同時讀到相同值，各自加 1 後寫回，造成 lost update。`volatile`無法防止，需要：

```java
synchronized void inc() { count++; }
// 或
AtomicInteger count = new AtomicInteger();
count.incrementAndGet(); // CAS，lock-free
```

## 適用情境

**`volatile` 適合：**

- 狀態旗標（stop flag）：單一寫入者、多個讀取者
    
    ```java
    volatile boolean running = true;while (running) { ... }
    ```
    
- 安全發布（safe publication）不可變物件的參照
- Double-checked locking 的 instance 欄位（JDK 5+ 語意下需宣告為 `volatile`，避免看到未完成建構的物件）
- 寫入不依賴當前值（no read-modify-write）的情況

**`synchronized` 適合：**

- 複合操作（check-then-act、read-modify-write）
- 需要維持多個變數之間的不變式（invariant）
- 需要 `wait()` / `notify()` 條件同步

## 效能

`volatile` 無 lock 取得與釋放成本，也不會導致執行緒 park，通常比 `synchronized` 輕量。`synchronized` 在 HotSpot 中有偏向鎖（JDK 15 起預設停用並已棄用）、輕量級鎖、重量級鎖的升級機制，無競爭時開銷已低，但競爭時涉及 OS 層級的阻塞與喚醒。

## 小結

`volatile` 只解決「可見性 + 有序性」，`synchronized` 同時解決「可見性 + 有序性 + 原子性（互斥）」。判斷標準：若對變數的更新取決於其當前值，或需要多個變數一致，就不能只用 `volatile`。