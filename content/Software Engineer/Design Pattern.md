
### GRASP 
通用責任分配原則
#### Controller：使用者請求不是前端責任
- **問題**：`GUI`直接處理使用者請求與後端（`DBMgr`, `Loan`, `Document`）互動，與 Business Object 緊密耦合，GUI 責任過多
![[Pasted image 20261214134929.png]]
- **解法**：把使用者請求交給 Controller
#### Expert: 資料庫不應該了解資料的方法
資料在哪個 class，對應方法就在哪個 class
問題：可否借閱、借閱狀態是書的資訊，`DBMgr`只掌握資料庫存取方式卻做了全部判斷![[Pasted image 20261214145740.png]]
解決方式：**把判斷和狀態變更從 `DBMgr` 移到擁有資料的物件**（`Loan`, `Document`）
。
![[Pasted image 20261214145931.png]]
#### Creator: 物件建立應該是由使用到的 Class 負責
- 問題：訂單裡有很多明細
```java
Item item = new Item('coffee', 2);
order.add(item);
// 呼叫端必須認識 `Order` 跟 `Item` 兩個類別
```

- 解決方法：`Order`自己建立（Creator）
```java
class Order {
	private List<Item> items = new ArrayList<>();
	
	void addItem(String name, int qty) {
		items.add(new Item(name, qty))
	}
}

// 呼叫端
order.addItem("coffee", 2);
```
  

### GoF 
解決特定情境的問題

#### Factory: Object Creation
將建立物件的過程（實例化）延後給 Factory 處理
```java
class OrderService {
	void completeOrder (String channel) {
		Sender sender;
		if (channel.equals("EMAIL"))
			sender = new EmailSender();
		else if (channel.equals("SMS"))
			sender = new SmsSender();
		sender.deliver("order complete");
	}
}
class PaymentService {
	//... 一樣 if-else, new
}
```
**solution**
![[Pasted image 20261209162507.png]]




#### Adapter: interface capatibility
把不相容的介面轉換成預期樣式
```java
class OrderService {
	LegacyLogger logger = new LegacyLogger();
	void create() { logger.writeLine(1, "order created"); }
}
class PaymentService {
	LegacyLogger logger = new LegacyLogger();
	void pay() { logger.writeLine(1, "paid"); }
}
// ....
```
**solution**
- 舊版介面作為 adpatee，呼叫方式 `<目標 Interface> name = new Adapter(new Adaptee);`
![[Pasted image 20261209152712.png]]
#### Composite : recursive 關係
以相同介面處理單元跟複合物件，可以處理 recursive whole-part relationship 
- ex. `File`$\in$ `Directory`
- 適用：樹狀 part-whole 結構，如 File System, UX 元件樹
```java
class Directory { // Directory 包含 file 跟子 directory
	List<File> files = new ArrayList<>();
	List<Directory> sebDirs = new AryayList<>();
	
	int getSize() {
		int total = 0;
		for (File f : files)
			total += f.size;
		for (Directory d : subDirs)
			total += d.getSize();
		return total;
	}
}
```
**問題**
- `Direcotry.getSize()`是對每個 child (`file`)呼叫 `getSize()`直到`File`終止
- 新增類型(ex. `Page`) 要多一個 List 跟 Loop
**Solution**
![[Pasted image 20261209011246.png]]




#### Iterator: Data Structure access
不暴露資料結構，依序走訪集合
```java
class BookShelf {
	public Book[] books; // 暴露內部結構
}

for (int i = 0; i < shelf.books.length; i++) {
	System.out.println(shelf.books[i].titls());
}
```
問題：
- 改成 `List`或樹狀結構，所有走訪都要改
- 可直接寫內部結構 `books[0]=null`
**solution**
![[Pasted image 20261209110755.png]]
- 由 `Iterable` / `Aggregate` 產生對應 object `Iterator` 
	- `Iterator it = aggregateObject.createIterator()` 
- 問題：如果 `Iterator` 存取 `private` data 會違反封裝原則
##### note: Java Collection
![[Pasted image 20261209121416.png]]


#### Strategy: Algorithm
封裝衣群可互換的演算法
- 適用：同個行為有多種實作，需要在執行期間切換，取代大量的 `if`/`else`（Open / Closed Principle）
```java
public class Order {
	private final int subtotal;
	private final String discountType; // "NONE"/ "MEMBER" / "VIP"
	
	Order(int subtotal, String discountType) {...}
	
	int getTotal() {
		if (discountType.equals("NONE"))
			return subtotal;
		else if (discountType.equals("MEMBER"))
			return subtotal * 90 / 100;
		else if (discountType.equals("VIP"))
			return subtotal * 80 / 100;
		// ....
	}
}
```
**solution**
![[Pasted image 20261209130234.png]]
Strategy pattern 缺點：
- 會產生較多的 class
- 所有 algorithm 必須符合相同的 interface，都要實作相同的 interface


#### State: Object Status
物件行為隨物件狀態改變
- 用途：取代以狀態做分支的大量 `if-else` / `switch`
- **與 Strategy 差異**：類別圖結構相同。但 Strategy 由 Client 選擇 algorithm (`stub`or`random`?)，State 由物件當前 state 決定
```java
class Door {
	String state = "CLOSED";
	
	void push() {
		if (state.equals("CLOSED"))
			state = "OPEN";
		else if (state.equals("OPEN"))
			state = "CLOSED";
		else if (state.equals("LOCKED"))
			System.out.println("ERROR: 推不動")
	}
	void lock() {
		if (state.equals("CLOSED"))
			state = "LOCKED";
		// .... OPEN, LOCKED 時行為也都不一樣
	}
}
```
**solution**
![[Pasted image 20261209123304.png]]


#### Observer：Notify multiple observers
被觀察者（subject）狀態改變時自動通知所有觀察者，一對多廣播 Subject不應該知道有誰在聽
```java
class Subject {
	 // Subject  -- 1:M --> phone, email...
	PhoneDisplay phone = new PhoneDisplay();
	EmailAlert email = new EmailAlert();
	
	void updatePrice(int price) {
		phone.show(p);
		email.show(p);
	}
}
```
- Subject `Stock` 依賴每個 Observer 的具體類別
- 新增觀察者（ex. `SMS`）要些改 `Stock`
**solution**
![[Pasted image 20261209145051.png]]
- Subject 不再依賴 Observer 具體類別



#### Example 產品銷售系統（catalog, product, unit）

| Pattern   | 用在哪                        | 說明                                                                           |
| --------- | -------------------------- | ---------------------------------------------------------------------------- |
| Strategy  | 價格計算（折扣價格、運費價格..）          | 若用 `if-else`，每新增一種算法都要修改原類別。Strategy 將各算法封裝成實作同一介面的類別，可在執行期間替換               |
| Observer  | 貨到通知功能（SMS、APP通知）          | 補貨通知與通知管道是一對多相依，透過 Observer 解耦自動通知                                           |
| Composite | 商品種類（3C 種類可以包含電腦子類跟單一滑鼠商品） | `catelog` 3C 包含子 `catelog` 電腦 跟 `product` 產品，是 recursive 關係，透過同個介面操作單一產品跟子類別 |
![[Pasted image 20261215111509.png]]
