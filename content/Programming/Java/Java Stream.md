支援「依序處理資料」的抽象序列，本身不存資料，而是對來源做一連串運算 ex. `map`, `filter`, `collect`
- 等價於傳統

```java
String line = "3 5 7";
String[] parts =  line.split("\\s+"); // {"3", "5", "7"}
Stream<String> s = Arrays.Stream(parts); // 元素："3", "5", "7"
IntStream is = s.mapToInt(Integer::parseInt); // 元素： 3, 5, 7
int[] arr1 = is.toArray();
```
- 也等價於
```java
StringTokenizer st = new StringTokenizer(line);
int[] arr2 = new int[st.countTokens()];
for (int i = 0; i < arr2.length; i++)
	arr2[i] = Integer.parseInt(st.nextToken());
```

用於 BufferReader
```java
Array.stream(br.readline().trim().split("\\s+")).mapToInt(Integer::parseInt).toArray();
```
1. `br.readLine()`：從 BufferedReader 讀一行，得到字串 `"3 5 7"`。
2. `.trim()`：去掉頭尾空白。
3. `.split("\\s+")`：用正規表示式 `\s+`（一個或多個空白）切開，得到 `String[]{"3","5","7"}`。用 `\\s+` 而不是 `" "`，是為了處理連續多個空白。
4. `Arrays.stream(...)`：把 `String[]` 轉成 `Stream<String>`。
5. `.mapToInt(Integer::parseInt)`：每個字串用 `Integer.parseInt` 轉成 int，得到 `IntStream`。`Integer::parseInt` 是 method reference，等同 `s -> Integer.parseInt(s)`。
6. `.toArray()`：`IntStream` 轉成 `int[]`，結果是 `{3, 5, 7}`。