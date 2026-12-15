## Java `SplittableRandom`

`java.util.SplittableRandom` 是 Java 8 加入的 PRNG（`java.util` 套件）。它的設計目標是在 fork/join 或平行 stream 中，讓每個 task 取得獨立的 generator 並維持可重現性。

### 演算法與內部狀態

實作是 **SplitMix64**（Steele, Lea, Flood, _Fast Splittable Pseudorandom Number Generators_, OOPSLA 2014）。

- 狀態：`long seed` 加上一個奇數 `long gamma`，共 128 bit。
- 推進：`seed += gamma`（mod 2⁶⁴）。因為 gamma 是奇數，單一 generator 的週期為 2⁶⁴。
- 輸出：對 seed 做 `mix64`，這是 MurmurHash3 finalizer 的變體，由 xor-shift 和乘法組成，用來打散 Weyl sequence 的線性結構。
- 預設 gamma 為 `GOLDEN_GAMMA = 0x9e3779b97f4a7c15L`（2⁶⁴ / φ）。

### `split()` 機制

`split()` 回傳一個新的 `SplittableRandom`：

- 新 seed 取自父 generator 的 `nextLong()`。
- 新 gamma 取自 `mixGamma(nextSeed())`。`mixGamma` 先把值設為奇數，再檢查相鄰 bit 的轉換數（`Long.bitCount(z ^ (z >>> 1))`）。轉換數少於 24 時，會對 gamma 做 `^= 0xaaaaaaaaaaaaaaaaL`。這是為了避免 gamma 的 bit pattern 過於規則，導致子序列之間相關。

結果是父、子 generator 各自獨立推進。split 的次數沒有限制，且 split 本身是確定性的：相同 seed 和相同的 split 順序會產生相同的序列。

### 主要 API

|方法|說明|
|---|---|
|`new SplittableRandom(long seed)`|指定 seed，可重現|
|`new SplittableRandom()`|seed 取自內部全域 generator（以 `AtomicLong` 管理，初始值來自系統時間），不可重現|
|`split()`|產生獨立的子 generator|
|`nextInt()` / `nextInt(bound)` / `nextInt(origin, bound)`|int 亂數|
|`nextLong()` / `nextDouble()` / `nextBoolean()`|其他基本型別|
|`ints()` / `longs()` / `doubles()`|回傳 stream，其 spliterator 以 `split()` 切分，適合平行處理|

Java 17 起（JEP 356），它實作 `RandomGenerator.SplittableGenerator`，並新增 `nextBytes` 等介面方法。

### 與其他 Generator 比較

||`Random`|`ThreadLocalRandom`|`SplittableRandom`|
|---|---|---|---|
|演算法|48-bit LCG|SplitMix 類，每執行緒一份|SplitMix64|
|Thread-safe|是（CAS，高競爭時有開銷）|是（thread-confined）|**否**|
|可指定 seed|是|否|是|
|可重現的平行亂數|否|否|是（確定性 split）|
|統計品質|較差|良好|良好|

### 使用範例
```java
import java.util.SplittableRandom;
import java.util.comcurrent.*;

public class Demo {
	public static void main(String[] args) throw Exception {
		SplittableRandom root = new SplittableRandom(42L);
		ExecutorService pool = Executors.newFixedThreadPool(4);
		// 在提交 task 的執行緒中依固定順序 split，結果才具確定性
		var futures = new java.util.ArrayList<Future<Double>>();
		for (int i = 0; i < 4; i++) {
			SplittableRandom rng = root.split(); // 每個 task 專屬
			futures.add(pool.submit()) -> {
				double sum = 0;
				for (int k = 0; k < 1_000_000; k++) sum += rng.nextDouble();
				return sum;
			}
		}
		for (var f : futures) System.out.println(f.get());
		pool.shutdown();
		
	}
}
```