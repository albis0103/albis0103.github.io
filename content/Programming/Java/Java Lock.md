## 總覽

| 項目               | ReentrantLock                          | ReentrantReadWriteLock                                                       | StampedLock (Java 8)                             |
| ---------------- | -------------------------------------- | ---------------------------------------------------------------------------- | ------------------------------------------------ |
| 實作 interface     | `Lock`                                 | `ReadWriteLock`                                                              | 無（提供 `asReadLock()` 等 view）                      |
| 底層               | AQS（exclusive）                         | AQS（`state` 高 16 bit 為讀計數，低 16 bit 為寫計數）                                     | 自有 CLH 變體佇列，非 AQS                                |
| 鎖模式              | 獨占                                     | 讀共享 / 寫獨占                                                                    | 寫獨占 / 悲觀讀共享 / **樂觀讀（無鎖）**                        |
| 可重入              | 是                                      | 是（讀、寫皆可）                                                                     | **否**                                            |
| 公平性選項            | 有                                      | 有                                                                            | 無                                                |
| Condition        | 有，可多個                                  | 僅 write lock 有；`readLock().newCondition()` 拋 `UnsupportedOperationException` | 無                                                |
| 鎖降級 (write→read) | 不適用                                    | 支援                                                                           | 以 `tryConvertToReadLock(stamp)`轉換                |
| 鎖升級 (read→write) | 不適用                                    | **不支援**（持讀鎖請求寫鎖會死鎖）                                                          | `tryConvertToWriteLock(stamp)`，失敗回傳 0            |
| 釋放方式             | `unlock()`                             | `unlock()`                                                                   | `unlock(stamp)`，需持有 `long`stamp                  |
| 可中斷 / 逾時         | `lockInterruptibly`、`tryLock(timeout)` | 同左                                                                           | `readLockInterruptibly`、`tryReadLock(timeout)` 等 |



```java
class Point {
    private double x, y;
    private final StampedLock sl = new StampedLock();

    double distanceFromOrigin() {
        long stamp = sl.tryOptimisticRead();   // 樂觀讀
        double cx = x, cy = y;                 // 複製到區域變數
        if (!sl.validate(stamp)) {             // 期間有寫入 → 退回悲觀讀
            stamp = sl.readLock();
            try { cx = x; cy = y; }
            finally { sl.unlockRead(stamp); }
        }
        return Math.hypot(cx, cy);
    }

    void move(double dx, double dy) {
        long stamp = sl.writeLock();
        try { x += dx; y += dy; }
        finally { sl.unlockWrite(stamp); }
    }
}
```

## 選用準則

- 需要 `Condition`、重入、公平性或與 `Lock` 介面相容：`ReentrantLock`。
- 讀多寫少，且需要重入、`Condition`（寫鎖端）或鎖降級的標準語意：`ReentrantReadWriteLock`。
- 讀遠多於寫、讀臨界區很短、追求最大讀取吞吐量，且能保證不重入：`StampedLock`（樂觀讀）。
- 寫入比例高時，讀寫鎖的額外記帳成本可能使其比單純的 `ReentrantLock` 或 `synchronized` 更慢，需實測。