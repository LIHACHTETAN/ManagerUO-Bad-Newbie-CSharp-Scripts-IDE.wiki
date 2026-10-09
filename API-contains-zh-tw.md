# contains

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

根據參數的類型檢查遮罩、子字串或陣列元素的所有位元是否存在。

## 完整語法

```text
contains(collection:Any, flag:Any) -> Integer
```

## 參數

- `collection` — Integer 表示位元掩碼，String 表示子字串，或 Array 表示元素。
- `flag` — 分別為 Integer-遮罩、String-子字串或所需的陣列值。

## 傳回值

Integer Boolean：1 - 符合條件，0 - 不滿足。對於 Integer 對，檢查 (collection AND mask)=mask，因此空遮罩始終給出 1。對於字串，空子字串匹配。嵌套 Array 和參考 Object 透過參考標識進行比較。異常 - Structure：具有相等欄位的相同聲明類型的值相等；欄位Array/Object保留其比較規則。搜尋不遍歷巢狀數組。

## 行為

- 比較外部元素不會更改集合。 Integer 1 等於 Decimal 1.0，但字串 "1" 不等於它們。
- 要比較兩個不同陣列的內容，請明確迭代它們的元素；相同的形式Array並不意味著相等。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. Contains

根據參數的類型檢查遮罩、子字串或陣列元素的所有位元是否存在。比較外部元素不會更改集合。 Integer 1 等於 Decimal 1.0，但字串 "1" 不等於它們。要比較兩個不同陣列的內容，請明確迭代它們的元素；外觀相同的Array並不代表平等。

```csharp
public int Contains(InjectionValue collection, InjectionValue flag)
        {
            if (collection.Kind == InjectionValueKind.Integer && flag.Kind == InjectionValueKind.Integer)
                return (collection.Integer & flag.Integer) == flag.Integer ? 1 : 0;
            if (collection.Kind == InjectionValueKind.String && flag.Kind == InjectionValueKind.String)
                return collection.String.IndexOf(flag.String, StringComparison.Ordinal) >= 0 ? 1 : 0;
            if (collection.Kind == InjectionValueKind.Array)
                return collection.Array.Any(value => value == flag) ? 1 : 0;
            return 0;
        }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 功能 `Contains`.

外部指令的結果：Integer Boolean：1 - 符合條件，0 - 不滿足。對於 Integer 對，檢查 (collection AND mask)=mask，因此空遮罩始終給出 1。對於字串，空子字串匹配。嵌套 Array 和參考 Object 透過參考標識進行比較。異常 - Structure：具有相等欄位的相同聲明類型的值相等；欄位Array/Object保留其比較規則。搜尋不遍歷巢狀數組。


## 範例

### 檢查清單項目

```vb
# 檢查清單項目
#
# 根據參數的類型檢查遮罩、子字串或陣列元素的所有位元是否存在。
#
# Integer Boolean：1 - 符合條件，0 - 不滿足。對於 Integer 對，檢查 (collection AND mask)=mask，因此空遮罩始終給出
# 1。對於字串，空子字串匹配。嵌套 Array 和參考 Object 透過參考標識進行比較。異常 -
# Structure：具有相等欄位的相同聲明類型的值相等；欄位Array/Object保留其比較規則。搜尋不遍歷巢狀數組。

SUB Main()
    # DIM values(1) 建立兩個元素。這個指令的第一個參數是 Array，第二個參數是數字 20。
    # 外部層級的匹配給出 1；不返回元素索引。

    # DIM values(1) 建立兩個元素。這個指令的第一個參數是 Array，第二個參數是數字 20。
    DIM values(1)
    values[0] = 10
    values[1] = 20
    IF contains(values, 20) THEN
        UO.Print('20 is in the array')
    END IF
END SUB
```

**參數與執行說明:**

- DIM values(1) 建立兩個元素。這個指令的第一個參數是 Array，第二個參數是數字 20。
- 外部層級的匹配給出 1；不返回元素索引。

### 不要將數字文字與數字混淆

```vb
# 不要將數字文字與數字混淆
#
# 根據參數的類型檢查遮罩、子字串或陣列元素的所有位元是否存在。
#
# Integer Boolean：1 - 符合條件，0 - 不滿足。對於 Integer 對，檢查 (collection AND mask)=mask，因此空遮罩始終給出
# 1。對於字串，空子字串匹配。嵌套 Array 和參考 Object 透過參考標識進行比較。異常 -
# Structure：具有相等欄位的相同聲明類型的值相等；欄位Array/Object保留其比較規則。搜尋不遍歷巢狀數組。

SUB Main()
    # DIM values(0) 建立一個元素。搜尋字串 "10" 在外觀上與 Integer 10 不同。
    # 結果0；該指令不會對字串執行隱式 val。

    # DIM values(0) 建立一個元素。搜尋字串 "10" 在外觀上與 Integer 10 不同。
    DIM values(0)
    values[0] = 10
    UO.Print(STR(contains(values, '10')))
END SUB
```

**參數與執行說明:**

- DIM values(0) 建立一個元素。搜尋字串 "10" 在外觀上與 Integer 10 不同。
- 結果0；該指令不會對字串執行隱式 val。

### 檢查對嵌套數組的引用

```vb
# 檢查對嵌套數組的引用
#
# 根據參數的類型檢查遮罩、子字串或陣列元素的所有位元是否存在。
#
# Integer Boolean：1 - 符合條件，0 - 不滿足。對於 Integer 對，檢查 (collection AND mask)=mask，因此空遮罩始終給出
# 1。對於字串，空子字串匹配。嵌套 Array 和參考 Object 透過參考標識進行比較。異常 -
# Structure：具有相等欄位的相同聲明類型的值相等；欄位Array/Object保留其比較規則。搜尋不遍歷巢狀數組。

SUB Main()
    # outer[0]包含相同的陣列child；兩者 DIM 都定義單一索引 0。
    # 結果1。另一個單獨建立的具有相同數字的陣列將產生 0。

    # outer[0]包含相同的陣列child；兩者 DIM 都定義單一索引 0。
    DIM child(0)
    DIM outer(0)
    outer[0] = child
    UO.Print(STR(contains(outer, child)))
END SUB
```

**參數與執行說明:**

- outer[0]包含相同的陣列child；兩者 DIM 都定義單一索引 0。
- 結果1。另一個單獨建立的具有相同數字的陣列將產生 0。

### 檢查位設定

```vb
# 檢查位設定
#
# 根據參數的類型檢查遮罩、子字串或陣列元素的所有位元是否存在。
#
# Integer Boolean：1 - 符合條件，0 - 不滿足。對於 Integer 對，檢查 (collection AND mask)=mask，因此空遮罩始終給出
# 1。對於字串，空子字串匹配。嵌套 Array 和參考 Object 透過參考標識進行比較。異常 -
# Structure：具有相等欄位的相同聲明類型的值相等；欄位Array/Object保留其比較規則。搜尋不遍歷巢狀數組。

SUB Main()
    # 7 具有位元 1、2、4；3 遮罩同時需要 1 和 2 位元。
    # 結果1。這不是兩個真數的邏輯 AND。

    # 7 具有位元 1、2、4；3 遮罩同時需要 1 和 2 位元。
    UO.Print(STR(contains(7, 3)))
END SUB
```

**參數與執行說明:**

- 7 具有位元 1、2、4；3 遮罩同時需要 1 和 2 位元。
- 結果1。這不是兩個真數的邏輯 AND。

### 查找字串的一部分

```vb
# 查找字串的一部分
#
# 根據參數的類型檢查遮罩、子字串或陣列元素的所有位元是否存在。
#
# Integer Boolean：1 - 符合條件，0 - 不滿足。對於 Integer 對，檢查 (collection AND mask)=mask，因此空遮罩始終給出
# 1。對於字串，空子字串匹配。嵌套 Array 和參考 Object 透過參考標識進行比較。異常 -
# Structure：具有相等欄位的相同聲明類型的值相等；欄位Array/Object保留其比較規則。搜尋不遍歷巢狀數組。

SUB Main()
    # 兩個參數都是 String，因此將搜尋確切的子字串。
    # 結果1；搜尋區分大小寫且不傳回位置。

    # 兩個參數都是 String，因此將搜尋確切的子字串。
    UO.Print(STR(contains('Iron ore', 'ore')))
END SUB
```

**參數與執行說明:**

- 兩個參數都是 String，因此將搜尋確切的子字串。
- 結果1；搜尋區分大小寫且不傳回位置。

---

[ru](API-contains) · [en](API-contains-en) · [uk](API-contains-uk) · [de](API-contains-de) · [fr](API-contains-fr) · [it](API-contains-it) · [es](API-contains-es) · [zh-tw](API-contains-zh-tw) · [ja](API-contains-ja) · [ko](API-contains-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
