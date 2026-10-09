# Dictionary

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

Dictionary() 建立鍵 → 值集合。請在回傳的物件上呼叫方法。數字鍵與文字鍵不同，"ore" 和 "Ore" 也不同。

## 完整語法

```text
Dictionary() -> Object
Dictionary(source:Any) -> Object
```

## 參數

- `source` — source：省略時建立空集合。List 接受陣列或 List；Dictionary 接受 Dictionary。複製外層容器，內層物件與陣列參考仍共用。

## 傳回值

建構函式回傳 Object:Dictionary。Item／索引／Get 回傳值；Count 回傳鍵數。ContainsKey/Remove 回傳 1=TRUE 或 0=FALSE。Add/Set/Clear 回傳 Unit；Keys/Values 回傳新的 Array。For Each 產生項目物件，Key() 回傳鍵，Value() 回傳值。

## 行為

- index / key：List 位置為從 0 開始的整數數值；Insert 也接受 Count()。Dictionary 的鍵可為文字或有限數字。數字 1 與 1.0 是相同鍵，文字 "1" 則不同。
- value：已初始化的 Basic 值，可包含陣列或集合。不能儲存 Unit。相等判斷比較數值、區分大小寫的文字，或陣列／物件的參考識別。
- fallback：鍵不存在時 Get 回傳此備用值，不插入鍵。所有引數，包括 fallback 運算式，都在方法呼叫前計算。
- Add 拒絕既有鍵且不覆寫。Set／索引指定新增或取代；Item／索引讀取要求鍵存在，Get 可使用備用值。Remove 在鍵不存在時回傳 0，Clear 清空字典。
- NaN、無限值、陣列、物件及 Unit 不能當鍵。鍵的順序未定義。每個走訪項目保留自己的鍵值對，不會隨下一次迭代改變。
- Keys/Values 建立淺層快照。要在走訪時刪除／取代，請走訪 Keys()；直接走訪字典則取得項目物件。
- 直接 For Each 期間修改集合（包括 Set），會在下一步產生可捕捉錯誤。Try/Finally 仍正常離開。被拒絕的修改不影響舊資料。
- 別名及 ByVal 引數共用集合。複製與快照只複製外層容器。索引式 ByRef 與複合指定只計算容器／鍵一次；重新指定變數不會改變已捕捉的回寫位置。
- 集合保存腳本本地資料。方法不移動遊戲物品，也不使用網路。以一個元素儲存的物品堆疊只占一個位置。

### 內部函數：參數、狀態與實際實現

分析了範例中 Dictionary 的建立以及隨後對物件方法的明確呼叫。建構子建立一個空字典或複製條目； Add 和索引 GetAt 在結果物件上以單獨的操作執行。

#### 1. BasicDictionary

Dictionary() 建立一個鍵→值字典。在接收到的物件上呼叫方法。數字鍵和文字鍵不同； "ore" 和 "Ore" 是不同的鍵。 index / key: 位置List是來自0的整數數值；Insert 也允許 Count()。鍵 Dictionary - 文字或最終數字。數字 1 和 1.0 是一個鍵，字串 "1" 是另一個鍵。 value：Basic的初始化值，包括陣列和巢狀集合。 Unit 無法儲存。比較數值、區分大小寫的文字或陣列/物件引用的識別。 fallback：Get如果沒有key則回傳該值，不加。所有參數（包括表達式 fallback）都會在呼叫該方法之前進行計算。 Add 不會覆蓋現有金鑰，但會產生錯誤。 Set 和鍵條目新增或取代值。 Item/index 需要一個鍵，Get 允許一個後備值。如果沒有key，Remove返回0；Clear 清除字典。 NaN、無限大、陣列、物件和 Unit 不允許作為鍵。不保證鍵的順序。每個搜尋條目都儲存自己的對；已儲存的記錄在下一次迭代中不會更改。 Keys/Values 返回淺拷貝。若要在迭代時刪除/替換，請使用 Keys(); For Each 使用字典本身產生記錄物件。在立即 For Each（包括 Set）期間更改集合會導致下一步中出現可捕獲的錯誤。 Try/Finally正確退出。失敗的更改保留原始資料。 ByVal 別名和參數共用一個公共集合。複製建構函式和快照僅複製外部容器。索引 ByRef 和複合賦值對容器/鍵進行一次評估；替換變數不會重新導向寫入。這是本地腳本資料：這些方法不會傳輸遊戲中的物品，也不會存取網路。一個棧儲存一個元素，佔用一個鍊錶位置。

```csharp
private static InjectionObject BasicDictionary() => new DictionaryObject();
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 功能 `BasicDictionary`.

#### 2. BasicDictionary

`BasicDictionary` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
private static InjectionObject BasicDictionary(InjectionValue source) => new DictionaryObject(source);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 功能 `BasicDictionary`.

#### 3. DictionaryObject

`DictionaryObject` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
internal DictionaryObject() : base("Dictionary")
        {
            Register(new NativeSubrutineDefinition("Add", (Action<InjectionValue, InjectionValue>)Add));
            Register(new NativeSubrutineDefinition("Item", (Func<InjectionValue, InjectionValue>)GetAt));
            Register(new NativeSubrutineDefinition("Set", (Action<InjectionValue, InjectionValue>)SetAt));
            Register(new NativeSubrutineDefinition("Get", (Func<InjectionValue, InjectionValue, InjectionValue>)Get));
            Register(new NativeSubrutineDefinition("Count", (Func<int>)Count));
            Register(new NativeSubrutineDefinition("ContainsKey", (Func<InjectionValue, int>)ContainsKey));
            Register(new NativeSubrutineDefinition("Remove", (Func<InjectionValue, int>)Remove));
            Register(new NativeSubrutineDefinition("Clear", (Action)Clear));
            Register(new NativeSubrutineDefinition("Keys", (Func<InjectionValue[]>)Keys));
            Register(new NativeSubrutineDefinition("Values", (Func<InjectionValue[]>)Values));
        }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/DictionaryObject.cs`; 功能 `DictionaryObject`.

#### 4. DictionaryObject

`DictionaryObject` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。錯誤分支拋出 StatementFailedException：程式碼中給出了條件。

```csharp
internal DictionaryObject(InjectionValue source) : this()
        {
            if (!(source.Object is DictionaryObject dictionary))
                throw new StatementFailedException("Dictionary(source) requires a Dictionary.");
            lock (dictionary.gate)
                foreach (var entry in dictionary.items) items.Add(entry.Key, entry.Value);
        }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/DictionaryObject.cs`; 功能 `DictionaryObject`.

#### 5. Add

`Add` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。錯誤分支拋出 StatementFailedException：程式碼中給出了條件。

```csharp
public void Add(InjectionValue key, InjectionValue value)
        {
            CollectionArguments.Key(key);
            CollectionArguments.Value(value);
            lock (gate)
            {
                if (items.ContainsKey(key)) throw new StatementFailedException($"Dictionary already contains key '{key}'.");
                items.Add(key, value);
                version++;
            }
        }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/DictionaryObject.cs`; 功能 `Add`.

#### 6. GetAt

`GetAt` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。錯誤分支拋出 StatementFailedException：程式碼中給出了條件。

```csharp
public InjectionValue GetAt(InjectionValue key)
        {
            CollectionArguments.Key(key);
            lock (gate)
            {
                if (items.TryGetValue(key, out var value)) return value;
                throw new StatementFailedException($"Dictionary key '{key}' was not found.");
            }
        }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/DictionaryObject.cs`; 功能 `GetAt`.

外部指令的結果：建構子傳回Object:Dictionary。 Item，讀取索引和 Get傳回值；Count — 鍵數。 ContainsKey/Remove 返回 1=TRUE 或 0=FALSE。 Add/Set/Clear 返回Unit;Keys/Values - 新款 Array。 For Each 產生記錄：Key() 回傳鍵，Value() 傳回值。


## 範例

### 鍵型別與備用值

```vb
# 鍵型別與備用值
#
# Dictionary() 建立鍵 → 值集合。請在回傳的物件上呼叫方法。數字鍵與文字鍵不同，"ore" 和 "Ore" 也不同。
#
# 建構函式回傳 Object:Dictionary。Item／索引／Get 回傳值；Count 回傳鍵數。ContainsKey/Remove 回傳 1=TRUE 或
# 0=FALSE。Add/Set/Clear 回傳 Unit；Keys/Values 回傳新的 Array。For Each 產生項目物件，Key() 回傳鍵，Value() 回傳值。

Option Explicit On
Sub Main()
    # "ore" 從 5 改為 8。數字鍵 1 存 2，文字鍵 "1" 存 3。Get("wood",7) 回傳 7，不插入鍵。Main 回傳 8*100+2*10+3+7，即 Integer
    # 830。

    Var values = Dictionary()
    values.Add("ore", 5)
    values.Set("ore", 8)
    values[1] = 2
    values["1"] = 3
    Return values.Item("ore")*100 + values[1]*10 + values["1"] + values.Get("wood", 7)
End Sub
```

**參數與執行說明:**

- "ore" 從 5 改為 8。數字鍵 1 存 2，文字鍵 "1" 存 3。Get("wood",7) 回傳 7，不插入鍵。Main 回傳 8*100+2*10+3+7，即 Integer 830。

### 項目、快照與刪除

```vb
# 項目、快照與刪除
#
# Dictionary() 建立鍵 → 值集合。請在回傳的物件上呼叫方法。數字鍵與文字鍵不同，"ore" 和 "Ore" 也不同。
#
# 建構函式回傳 Object:Dictionary。Item／索引／Get 回傳值；Count 回傳鍵數。ContainsKey/Remove 回傳 1=TRUE 或
# 0=FALSE。Add/Set/Clear 回傳 Unit；Keys/Values 回傳新的 Array。For Each 產生項目物件，Key() 回傳鍵，Value() 回傳值。

Option Explicit On
Sub Main()
    # 兩個值總和是 5。Keys() 快照允許走訪時刪除。copied 保留 ore=2，snapshot 保留兩個值。Clear 後 Count()=0。Main 回傳
    # 5*100+2*10+2+0，即 Integer 522。

    Var values = Dictionary()
    values.Add("ore", 2)
    values.Add("wood", 3)
    Var copied = Dictionary(values)
    Var snapshot = values.Values()
    Var total = 0
    For Each entry In values
        If values.ContainsKey(entry.Key()) Then
            total += entry.Value()
        End If
    Next
    For Each key In values.Keys()
        values.Remove(key)
    Next
    values.Clear()
    Return total*100 + copied["ore"]*10 + GetArrayLength(snapshot) + values.Count()
End Sub
```

**參數與執行說明:**

- 兩個值總和是 5。Keys() 快照允許走訪時刪除。copied 保留 ore=2，snapshot 保留兩個值。Clear 後 Count()=0。Main 回傳 5*100+2*10+2+0，即 Integer 522。

### 處理重複鍵

```vb
# 處理重複鍵
#
# Dictionary() 建立鍵 → 值集合。請在回傳的物件上呼叫方法。數字鍵與文字鍵不同，"ore" 和 "Ore" 也不同。
#
# 建構函式回傳 Object:Dictionary。Item／索引／Get 回傳值；Count 回傳鍵數。ContainsKey/Remove 回傳 1=TRUE 或
# 0=FALSE。Add/Set/Clear 回傳 Unit；Keys/Values 回傳新的 Array。For Each 產生項目物件，Key() 回傳鍵，Value() 回傳值。

Option Explicit On
Sub Main()
    # 第一次 Add 儲存 ore=4。第二次 Add 傳入 7 時發生錯誤，Catch 設定 caught=1。原來的 ore=4 保留。Main 回傳 4*10+1，即 Integer
    # 41。

    Var values = Dictionary()
    values.Add("ore", 4)
    Var caught = 0
    Try
        values.Add("ore", 7)
    Catch problem
        caught = 1
    End Try
    Return values["ore"]*10 + caught
End Sub
```

**參數與執行說明:**

- 第一次 Add 儲存 ore=4。第二次 Add 傳入 7 時發生錯誤，Catch 設定 caught=1。原來的 ore=4 保留。Main 回傳 4*10+1，即 Integer 41。

---

[ru](API-Dictionary) · [en](API-Dictionary-en) · [uk](API-Dictionary-uk) · [de](API-Dictionary-de) · [fr](API-Dictionary-fr) · [it](API-Dictionary-it) · [es](API-Dictionary-es) · [zh-tw](API-Dictionary-zh-tw) · [ja](API-Dictionary-ja) · [ko](API-Dictionary-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
