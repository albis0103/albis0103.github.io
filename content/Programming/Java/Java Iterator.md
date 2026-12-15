

## 定義

`java.util.Iterator<E>` 是 Collections Framework 中走訪集合元素的介面，把「走訪」與集合的內部資料結構分離。呼叫端只依賴 `hasNext()` / `next()`，不需要知道底層是陣列、連結串列、雜湊表還是樹。

## 介面方法

| 方法                                                   | 說明                                                               |
| ---------------------------------------------------- | ---------------------------------------------------------------- |
| `boolean hasNext()`                                  | 還有下一個元素則回傳 `true`                                                |
| `E next()`                                           | 回傳下一個元素並前進；沒有元素時拋出 `NoSuchElementException`                      |
| `default void remove()`                              | 刪除**最近一次 `next()` 回傳**的元素；預設實作拋出 `UnsupportedOperationException` |
| `default void forEachRemaining(Consumer<? super E>)` | 對剩餘元素逐一執行動作（Java 8+）                                             |

## Iterable 與 for-each

`Iterable<E>` 只有一個抽象方法 `Iterator<E> iterator()`。所有 `Collection` 都實作它。for-each 迴圈是語法糖，編譯器會展開成 Iterator 呼叫：

```java
List<String> list = List.of("a", "b", "c");

for (String s : list)
	System.out.println(s);
	
 // 等價於
 Iterator<String> it = list.iterator;
 while (it.hasNext()) {
	 String s = it.next();
	 System.out.println(s);
 }
```

注意：for-each 只能用於陣列和 `Iterable`，`Map` 本身不是 `Iterable`，需透過 `entrySet()`、`keySet()`、`values()` 取得。

## 走訪中刪除元素

走訪時直接呼叫集合的 `remove()` 或 `add()` 會觸發 `ConcurrentModificationException`。正確做法是使用 `Iterator.remove()`：

```java
List<Integer> nums = new ArrayList<>(List.of(1, 2, 3, 4, 5));
Iterator<Integer> it = nums.iterator();
while (it.hasNext()) {
    if (it.next() % 2 == 0) {
        it.remove();          // 正確
        // nums.remove(...)   // 會拋出 ConcurrentModificationException
    }
}
// Java 8+ 也可用 nums.removeIf(n -> n % 2 == 0);
```

`remove()` 的限制：每次 `next()` 之後最多只能呼叫一次，且不能在 `next()` 之前呼叫，否則拋出 `IllegalStateException`。

## Fail-fast 機制

`ArrayList`、`HashMap` 等的 Iterator 是 fail-fast：集合內部維護 `modCount`（結構性修改次數），Iterator 建立時記錄 `expectedModCount`，每次 `next()` 檢查兩者是否一致，不一致就拋出 `ConcurrentModificationException`。

- 這是 best-effort 的錯誤偵測，不保證在多執行緒下一定觸發，不能作為同步機制。
- `CopyOnWriteArrayList`、`ConcurrentHashMap` 的 Iterator 是 weakly consistent / snapshot 型，不會拋出此例外，但可能看不到走訪期間的修改。

## ListIterator

`ListIterator<E>` 繼承 `Iterator<E>`，只適用於 `List`，增加：

- 雙向走訪：`hasPrevious()`、`previous()`
- 索引：`nextIndex()`、`previousIndex()`
- 修改：`set(E)`、`add(E)`

```java
ListIterator<String> li = list.listIterator();
while (li.hasNext()) {
    String s = li.next();
    li.set(s.toUpperCase());
}
```

## 自訂 Iterator

實作 `Iterable<T>` 並回傳 `Iterator<T>`，即可讓自訂類別支援 for-each：

```java
public class Range implements Iterable<Integer> {
    private final int start, end;
    public Range(int start, int end) { this.start = start; this.end = end; }

    @Override
    public Iterator<Integer> iterator() {
        return new Iterator<>() {
            private int cur = start;
            public boolean hasNext() { return cur < end; }
            public Integer next() {
                if (!hasNext()) throw new NoSuchElementException();
                return cur++;
            }
        };
    }
}

for (int i : new Range(0, 5)) { System.out.println(i); }
```

## 與其他走訪機制的關係

- **Enumeration**：舊版介面（`Vector`、`Hashtable`），沒有 `remove()`，已被 Iterator 取代。
- **Spliterator**（Java 8+）：支援平行走訪，把資料來源切分給多個執行緒，是 `Stream` 的底層機制。`Iterable.spliterator()` 預設由 `iterator()` 包裝而成。
- **Stream**：宣告式、可平行、一次性；需要走訪中刪除元素或雙向移動時，仍然要用 Iterator。

## 重點整理

1. Iterator 是單向、一次性的，走到尾端後不能重置，需重新呼叫 `iterator()`。
2. 走訪中要修改集合結構，使用 `Iterator.remove()` 或 `removeIf()`。
3. 自訂類別實作 `Iterable<T>` 即可使用 for-each。
4. 多執行緒場景請使用 `java.util.concurrent` 的集合，不要依賴 fail-fast。

需要的話，我可以再補充 `HashMap` 的 Iterator 內部實作，或 Iterator 與 Stream 的效能比較。