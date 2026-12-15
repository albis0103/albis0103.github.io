##### JMM (Java Memory Model)
以 **happens-before** 定義 thread 寫入何時對另個 thread 可見

| 機制                        | happens-before                            |
| ------------------------- | ----------------------------------------- |
| `synchronized`            | unlock 先於 monitor 的 後續 lock               |
| `volatile`                | volatile 變數的寫 先於 後續讀                      |
| `Thread.start()`/`join()` | start 前動作 新 thread 可見，thread 結束 join返回者可見 |
| `final`                   | 建構完成後 final 變數可安全讀取                       |
- 原子性：`volatile`不保證
- 可見性：寫入何時被其他 thread 看見
- 有序性：指令重排序的限制

##### Lock
`java.util.concurrenct.locks`[[Java Lock]]
- `ReentrantLock`：支援 `tryLock`，可中斷，公平
- `ReadWriteLock`
- `StampedLock`：支援 optimistic
##### Atomic Class
底層用 CPU 的 CAS (compare-and-swap)，屬於 lock free
- `AtomicInteger`, `LongAdder`


##### Executor
`ThreadPoolExecutor`有七的參數
- `corePoolSize`（核心Thread數）、`maximumPoolSize`（最大Thread數）
- `keepAliveTime`（閑置存活時間）、`unit`（`keepAliveTime`單位）
- `workQueue`：暫存等待任務
	- `ArrayBlockingQueue`（指定容量，有界）、`LinkedBlockingQueue`（可無界）、`SynchronousQueue`（不儲存元素，將任務交辦執行）
		- `put(e)`：佇列滿時阻塞。
		- `take()`：佇列空時阻塞。
		- `offer(e)`：滿時立即回傳 `false`（`ThreadPoolExecutor` 使用此方法）。
		- `offer(e, timeout, unit)` / `poll(timeout, unit)`：帶逾時。
- `threadFactory`可自訂 thread name, daemon狀態, priority
- `handler`：拒絕策略，當 queue 已滿且 thread 達到上限時處理新任務
	- `AbortPolicy`（預設）：丟出 `RejectedExecutionException`。
	- `CallerRunsPolicy`：由提交任務的呼叫端執行緒自己執行該任務。
	- `DiscardPolicy`：靜默丟棄新任務，不丟例外。
	- `DiscardOldestPolicy`：丟棄佇列中最舊的任務，再嘗試重新提交新任務。

#### Future
`Future<V>`：非同步計算的結果 handle，由 `ExecutorService.commit(Callable<V>)`回傳
```java
ExecutorService pool = Executors.newFixedThreadPool(4);
Future<Integer> f = pool.submit(() -> compute());

f.isDone();// 是否完成（正常、例外、取消皆為 true）
f.get(); // blocking 直到完成；任務拋例外時包成 ExecutionException
f.get(1, TimeUnit.SECONDS); // 逾時拋 TimeoutException
f.cancel(true); // mayInterruptIfRunning
f.isCancelled();

```
限制：
- 不支援 callback ，無法宣告「完成後執 X 」
- 不能組合多個 Future
- 不能設定完成 (complete) 一個 Future
#### CompletableFuture
實作 `Future` 與 `CompletionStage`。`CompletionStage` 定義 non-blocking 的 callback組合
- callback 鏈 表達依賴關係，不用 blocking 等待
- 手動完成：`complete(value)`, `completeExeceptionally(ex)`
- 組合多個 非同步 stage

##### 轉換與消費

|方法|輸入 → 輸出|對應概念|
|---|---|---|
|`thenApply(Function<T,U>)`|T → U|map|
|`thenAccept(Consumer<T>)`|T → void|消費結果|
|`thenRun(Runnable)`|忽略結果|完成後執行|
|`thenCompose(Function<T, CompletionStage<U>>)`|T → CF<U>，展平|flatMap|
|`thenCombine(other, BiFunction)`|兩個獨立 future 都完成後合併|zip|

`thenApply` 傳入的函式若回傳 `CompletableFuture`，結果會是巢狀的 `CF<CF<U>>`。依賴另一個非同步呼叫時應使用 `thenCompose`。
```java
ExecutorService io = Executor.newFixedThreadPool(8);

CompletableFuture<String> user = CompletableFuture.supplyAsync(() -> getUser(id), io);
CompletableFuture<String> order = CompletableFuture.supplyAsync(() -> getOrder(id), io);

Completable Future<String> result = user
	.thenCombine(order, (u, o) -> u + ":" + o) 
	// 兩個獨立呼叫並行後合併
	.thenCompose(s -> CompletableFuture.supplyApply(() -> enrich(s), io))
	//依賴另個 非同步呼叫
	.orTimeOut(2, TimeUnit.SECOUDS)
	.exceptionally(ex -> "feedback");
	
System.out.println(result.join());
```



```java
ExecutorService pool = new ThreadPoolExecutor (
	4, 8, 
	60, TimeUnit.SECOUNDS,
	new ArrayBlockingQueue<>(100),
	new ThreadPoolExecutor.CallerRunsPolicy()
);

Future<Integer> f = pool.submit(() -> compute());
int result = f.get(); // blocking 等待
pool.shutdown();
```

##### TimeUnit
表示時間單位（`NANOSECONDS`, `MICROSECONDS`, `MILLISECONDS`, `SECONDS`, `MINUTES`, `HOURS`, `DAYS`）
- 轉換：`TimuUnit.SECONDS.toMillis(5)`


#### Examples
Core=2, max=3, queue容量=2, 提交 10 個耗時 300 ms 任務，用 `AbortPolicy`
```java
import java.util.ArrayList;
import java.util.List;
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.LinkedBlockingQueue;
import java.util.concurrent.RejectedExecutionException;
import java.util.concurrent.ThreadPoolExecutor;
import java.util.concurrent.TimeUnit;
import java.util.concurrent.atomic.AtomicInteger;

public class PoolDemo {
    public static void main(String[] args) throws Exception {
        AtomicInteger done = new AtomicInteger();
        AtomicInteger rejected = new AtomicInteger();

        ThreadPoolExecutor pool = new ThreadPoolExecutor(
                2, 4, 30, TimeUnit.SECONDS,
                new LinkedBlockingQueue<>(2),
                new ThreadPoolExecutor.AbortPolicy());

        List<CompletableFuture<Integer>> futures = new ArrayList<>();
        for (int i = 0; i < 10; i++) {
            try {
                futures.add(CompletableFuture.supplyAsync(() -> {
                    try { TimeUnit.MILLISECONDS.sleep(300); } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
                    return done.incrementAndGet();
                }, pool));
            } catch (RejectedExecutionException e) {
                rejected.incrementAndGet();
            }
        }
        CompletableFuture.allOf(futures.toArray(new CompletableFuture[0])).join();
        pool.shutdown();
        pool.awaitTermination(5, TimeUnit.SECONDS);
        System.out.println("accepted=" + futures.size() + " done=" + done.get() + " rejected=" + rejected.get());
    }
}
```

#### 其他並行機制

- **Fork/Join**：`ForkJoinPool` 採 work-stealing，適合可遞迴切分的 CPU 密集運算（`RecursiveTask<V>`）。Parallel stream 使用 common pool，操作須無狀態、無副作用。
- **Virtual Threads（Java 21, JEP 444）**：JVM 排程的輕量 thread，阻塞 I/O 時 unmount carrier thread，適合高併發 I/O；不提升 CPU 密集型吞吐量。`Executors.newVirtualThreadPerTaskExecutor()` 建立，不應池化。
- **Structured Concurrency / ScopedValue**：子任務生命週期限制在父作用域內；`ScopedValue` 為 `ThreadLocal` 的不可變替代（API 隨 JDK 版本演進）。