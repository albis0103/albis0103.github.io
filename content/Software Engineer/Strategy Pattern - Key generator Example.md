封裝衣群可互換的演算法
- 適用：同個行為有多種實作，需要在執行期間切換，取代大量的 `if`/`else`（Open / Closed Principle）
```java
public class KeyGeneratorContext {
	private final boolean isTesting;
	private final SecureRandom random = new SecureRandom();
	
	public KeyGeneratorContext(boolean isTesting) {
		this.isTesting = isTesting;
	}
	
	public byte[] getKey() {
		if (isTesting) {			 // (A) Testing 邏輯
			byte[] key = new byte[] {1, 2, 3, 4};
			return key;
		}			 // 加入其他 keygenerator, getKey裡面都要加 if / else
		else {						 // (B) 正式邏輯
			byte[] key = new byte[32];
			random.nextBytes(key);
			return key;
		}
	}
}
```
**solution**
![[Pasted image 20261209104838.png]]
Strategy pattern 缺點：
- 會產生較多的 class
- 所有 algorithm 必須符合相同的 interface，都要實作相同的 interface
