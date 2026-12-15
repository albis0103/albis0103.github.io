### 必會
1. `Scanner`的 `nextInt()`要接`nextLine()`吃掉換行
2. 資料大用`BufferedReader` + `StringTokenizer`
3. 大量輸出用 `StringBuilder`

##### 模板一 (Scanner)

```java
import java.util.*;

public class Solution {
	public static void main(String[] args) {
		Scanner sc = new Scanner(System.in);
		
		int n = sc.nextInt(); // 讀一個整數
		int[] arr = new int[n];
		for (int i = 0; i < n; i++)
			arr[i] = sc.nextInt();
			
		sc.nextline();  // nextInt 之後要讀下行要現吃掉換行
		String line = sc.nextLine();
		
		while (sc.hasNext()) // 讀到 EOF
			String token = sc.next();
			
		//...
	}
}
```

##### 模板二（BufferedReader）
```java
import java.io.*;
import java.util.*;

public class solution {
	public static void main(String[] args) {
		BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
		
		int n = Integer.parsInt(br.readLine().trim()); // 一行一個整數
		
		StringTokenizer st = new StringTokenizer(br.readLine());
		int[] arr = new int[n];
		for (int i = 0; i < n; i++)
			arr[i] = Integer.parseInt(st.nextToken()); // 一行多個整數
			
		StringBuilder sb = new StringBulder()
		for (int a : arr)
			sb.append(a).append(' ');
	}
}
```

| Python                                | Java(Scanner)                  | Java(BufferReader)                                                                        |
| ------------------------------------- | ------------------------------ | ----------------------------------------------------------------------------------------- |
| `s = input()`                         | `String s = sc.nextLine();`    | `String s = br.readLine();`                                                               |
| `n = int(input())`                    | `int n = sc.nextInt()`         | `int n = Integer.parseInt(b.readLine().trim())`                                           |
| `s1 = input().split()[0]`             | `String s1 = sc.next();`       | `st.nextToken()`                                                                          |
| `a = list(map(int, input().split()))` | 迴圈 `nextInt()`                 | `Arrays.stream(br.readLine().trim().split("\\s+")).mapToInt(Integer::parseInt).toArray()` |
| `print(f"{x: .2f}")`                  | `System.out.println("%.2f"),x` | same                                                                                      |
| `for line in sys.stdin`               | `while (sc.hasNext())`         | `while ((line = br.readLine()) != null)`                                                  |

#### Scanner 標準模板
```java
import java.io.*;
import java.util.*;

public class solution {
	public static void main (String[] args) {
		Scanner sc = new Scanner(System.in);
		// ...
		sc.close();
	}
}
```
第一行數字 $n$ ，第二行 $n$ 個數字
```java
int n = sc.nextInt();
int[] arr = new int[n];
for (int i = 0; i < n; i++)
	arr[i] = sc.nextInt();
```
$n \times m$ 矩陣
```java
int n = sc.nextInt(), m = sc.nextInt();
int[][] mtx = new int[n][m];
for (int i = 0; i < n; i++) {
	for (int j = 0; j < m; j++) {
		mtx[i][j] = sc.nextInt();
	}
}
```
讀到 **EOF**
```java
while (sc.hasNextInt()) {
	int x = sc.nextInt();
	//...
}
```
##### 其他類型
- `nextLong()`, `nextDouble()`, `nextBoolean`, `next()`

#### BufferedReader + StringTokenizer
```java
import java.io.*;
import java.util.*;

public class solution {
	public static void main(String[] args) throws IOException {
		BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
		
		int n = Integer.parseInt(br.readLline().trim());
		int[] arr = new int[n];
		
		StringTokenizer st = new StringTokenizer(br.readLine());
		int[] arr = new int[n];
		for (int i = 0; i < n; i++)
			arr[i] = Integer.parseInt(st.nextToken());
			
		// 一行兩個數字
		StringTokenizer tt = new StringTokenizer(br.readLine());
		int x = Integer.parseInt(st.nextToken());
		int y = Integer.parseInt(st.nextToken());
		
		// 讀到 EOF
		String line;
		while ((line = br.readLine()) != null) {
			// process...
		}
	}
}
```