這是 **Java 的 record 宣告**（Java 16 正式加入，JEP 395），用來定義不可變的資料載體類別（immutable data carrier）。


## 特性與限制

- 所有欄位皆為 `private final`，沒有 setter，建立後不可變（淺層不可變：若 component 是可變物件，其內容仍可改）。
- 類別隱含為 `final`，不能被繼承，也不能 `extends` 其他類別（已隱含繼承 `java.lang.Record`），但可以 `implements`interface。
- 不能宣告額外的 instance field，但可以有 `static` 欄位、方法、巢狀型別。

## 語法

```java
record ItemDef(String name, int price, int prepMin) {}
```

- `record`：關鍵字，宣告 record class
- `ItemDef`：型別名稱
- `(String name, int price, int prepMin)`：record header，宣告 **components**
- `{}`：類別本體，這裡為空

## 編譯器自動產生的成員

等價於下面這個類別（概念上）：

```java
final class ItemDef extends java.lang.Record {
    private final String name;
    private final int price;
    private final int prepMin;

    ItemDef(String name, int price, int prepMin) {   // canonical constructor
        this.name = name;
        this.price = price;
        this.prepMin = prepMin;
    }

    public String name()   { return name; }          // accessor，不是 getName()
    public int price()     { return price; }
    public int prepMin()   { return prepMin; }

    // equals / hashCode / toString 依所有 components 自動實作
}
```

使用方式：

```java
ItemDef item = new ItemDef("拿鐵", 120, 3);
item.name();      // "拿鐵"
item.price();     // 120
System.out.println(item);  // ItemDef[name=拿鐵, price=120, prepMin=3]
```


- 可自訂 compact constructor 做驗證：

```java
record ItemDef(String name, int price, int prepMin) {
    ItemDef {
        if (price < 0) throw new IllegalArgumentException("price < 0");
    }
}
```

- `equals` 是值語意（value-based）：兩個 component 都相等的 record 即相等。

## 你貼的程式碼

你貼的內容同一行重複了兩次：

```java
record ItemDef(String name, int price, int prepMin) {}record ItemDef(String name, int price, int prepMin) {}
```

這樣會 **編譯失敗**（重複定義 `ItemDef`，且同一個 scope 下不能有兩個同名型別）。只保留一份即可。