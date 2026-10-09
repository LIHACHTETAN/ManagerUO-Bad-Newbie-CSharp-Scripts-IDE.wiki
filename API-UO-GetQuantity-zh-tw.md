# UO.GetQuantity

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

讀取一個項目堆疊中的單位數量。

## 完整語法

```text
UO.GetQuantity(ObjID:Any) -> Any
UO.GetQuantity(id:Integer) -> Integer
UO.GetQuantity(id:String) -> Integer
```

## 參數

- `id` — Serial/ID 對象，不是 graphic/type。數字， hex- 字串，標準名稱 self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse 或姓名 AddObject。必須設定別名；檢查是否存在 Exists。在註冊形式中，不使用任何參數 self。對於這支球隊 id 必需的。
- `ObjID` — Serial/ID 對象，不是 graphic/type。數字， hex- 字串，標準名稱 self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse 或姓名 AddObject。必須設定別名；檢查是否存在 Exists。在註冊形式中，不使用任何參數 self。對於這支球隊 id 必需的。

## 傳回值

Integer — 特定項目的欄位 Amount。 1000 單元的堆疊通常會傳回 1000；單品 - 1。對於未知的 serial 和角色，返回 0。這不是箱子中子物品的數量，也不是MassMove指令的items限制。

## 行為

- 讀取客戶端已知的最新資料；更新請求不會傳送到伺服器。
- 未知物件和尚未檢索的屬性可以具有 null/空值。檢查Exists和特定動作的條件。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. GetQuantity

讀取一個項目堆疊中的單位數量。讀取客戶端已知的最新資料；更新請求不會傳送到伺服器。未知物件和尚未檢索的屬性可以具有 null/空值。檢查Exists和特定動作的條件。

```csharp
public int GetQuantity(string id) => GetQuantity(GetObject(id));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `GetQuantity`.

#### 2. GetQuantity

`GetQuantity` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。此階段稱為`GetQuantity`。

```csharp
public int GetQuantity(int id) => bridge.GetQuantity(id);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `GetQuantity`.

#### 3. ExecuteClientApiCompatibility

`ExecuteClientApiCompatibility` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。此階段稱為`GetQuantity`。

```csharp
case "getquantity": return new InjectionValue(bridge.GetQuantity(Arg(0)));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 4. GetQuantity

`GetQuantity` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public int GetQuantity(int id) => Invoke(() => _world.Items.Get((uint)id) is Item item && !item.IsDestroyed ? item.Amount : 0);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetQuantity`.

外部命令的結果：Integer - 特定項目的欄位 Amount。 1000 單元的堆疊通常會傳回 1000；單品 - 1。對於未知的 serial 和角色，返回 0。這不是箱子中子物品的數量，也不是MassMove指令的items限制。


## 範例

### 查看找到的堆疊大小

```vb
# 查看找到的堆疊大小
#
# 讀取一個項目堆疊中的單位數量。
#
# Integer — 特定項目的欄位 Amount。 1000 單元的堆疊通常會傳回 1000；單品 - 1。對於未知的 serial 和角色，返回
# 0。這不是箱子中子物品的數量，也不是MassMove指令的items限制。

SUB Main()
    # FindType正在尋找背包中任何顏色的type金色。
    # gold 包含 1 個 serial，因此 amount 僅適用於找到的一個堆疊。

    # FindType正在尋找背包中任何顏色的type金色。
    VAR gold = UO.FindType(0x0EED, -1, 'backpack')
    IF gold <> '' THEN
        VAR amount = UO.GetQuantity(gold)
        UO.Print('Units in this stack: ' + STR(amount))
    END IF
END SUB
```

**參數與執行說明:**

- FindType正在尋找背包中任何顏色的type金色。
- gold 包含 1 個 serial，因此 amount 僅適用於找到的一個堆疊。

### 檢查最少數量

```vb
# 檢查最少數量
#
# 讀取一個項目堆疊中的單位數量。
#
# Integer — 特定項目的欄位 Amount。 1000 單元的堆疊通常會傳回 1000；單品 - 1。對於未知的 serial 和角色，返回
# 0。這不是箱子中子物品的數量，也不是MassMove指令的items限制。

SUB Main()
    # id=sample - 最後使用的物品。
    # 50 表示該堆疊中的那些。個體items的50這裡不計算在內。

    # id=sample - 最後使用的物品。
    VAR sample = UO.GetSerial('lastobject')
    IF UO.Exists(sample) THEN
        IF UO.GetQuantity(sample) >= 50 THEN
            UO.Print('At least 50 units in this item')
        END IF
    END IF
END SUB
```

**參數與執行說明:**

- id=sample - 最後使用的物品。
- 50 表示該堆疊中的那些。個體items的50這裡不計算在內。

### 區分堆疊數和單元數

```vb
# 區分堆疊數和單元數
#
# 讀取一個項目堆疊中的單位數量。
#
# Integer — 特定項目的欄位 Amount。 1000 單元的堆疊通常會傳回 1000；單品 - 1。對於未知的 serial 和角色，返回
# 0。這不是箱子中子物品的數量，也不是MassMove指令的items限制。

SUB Main()
    # FindCount 指最後一次搜尋結果； GetQuantity - 到一個 serial。
    # 數字可能相差很大。 MassMove quantity 限制整個 items，包括堆疊。

    # FindCount 指最後一次搜尋結果； GetQuantity - 到一個 serial。
    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    VAR stacks = UO.FindCount()
    IF item <> '' THEN
        VAR units = UO.GetQuantity(item)
        UO.Print('Matching items: ' + STR(stacks))
        UO.Print('Units in selected item: ' + STR(units))
    END IF
END SUB
```

**參數與執行說明:**

- FindCount 指最後一次搜尋結果； GetQuantity - 到一個 serial。
- 數字可能相差很大。 MassMove quantity 限制整個 items，包括堆疊。

---

[ru](API-UO-GetQuantity) · [en](API-UO-GetQuantity-en) · [uk](API-UO-GetQuantity-uk) · [de](API-UO-GetQuantity-de) · [fr](API-UO-GetQuantity-fr) · [it](API-UO-GetQuantity-it) · [es](API-UO-GetQuantity-es) · [zh-tw](API-UO-GetQuantity-zh-tw) · [ja](API-UO-GetQuantity-ja) · [ko](API-UO-GetQuantity-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
