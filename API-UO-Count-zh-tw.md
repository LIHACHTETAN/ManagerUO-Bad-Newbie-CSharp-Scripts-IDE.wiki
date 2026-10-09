# UO.Count

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

執行搜尋並彙總找到的項目的單位。

## 完整語法

```text
UO.Count(type:Any) -> Integer
UO.Count(type:Any, color:Any) -> Integer
UO.Count(type:Any, color:Any, container:Any) -> Integer
```

## 參數

- `type` — 項目的 Graphic/type（例如 0x0EED），而不是 serial。 -1 或 0xFFFF - 任何 type。
- `ObjType` — 項目的 Graphic/type（例如 0x0EED），而不是 serial。 -1 或 0xFFFF - 任何 type。
- `color` — Hue 項； -1 或 0xFFFF - 任何顏色。在 Count(type) 和 CountGround(type) 中，預設值為 -1。
- `Color` — Hue 項； -1 或 0xFFFF - 任何顏色。在 Count(type) 和 CountGround(type) 中，預設值為 -1。
- `container` — 在 Count(type,color,container): my 或數字 -1 - 其根所有者的所有項目 self （包括設備和隨附的包）； backpack/serial — 指定容器的內容物是遞歸的； UO.Ground()，顯式 0/"0", ground 或者 1 - 物體和 Mobile 在地面上。在 CountEx 數值 -1 和 0xFFFFFFFF 也指地球，具體的 serial - 僅直接內容。 CountEx 接受 backpack 和名字 AddObject;未知名稱會導致腳本錯誤。檢查您收到了什麼 serial 呼叫前：顯式 null 選擇地面而不是遺失容器。
- `Container` — 在 Count(type,color,container): my 或數字 -1 - 其根所有者的所有項目 self （包括設備和隨附的包）； backpack/serial — 指定容器的內容物是遞歸的； UO.Ground()，顯式 0/"0", ground 或者 1 - 物體和 Mobile 在地面上。在 CountEx 數值 -1 和 0xFFFFFFFF 也指地球，具體的 serial - 僅直接內容。 CountEx 接受 backpack 和名字 AddObject;未知名稱會導致腳本錯誤。檢查您收到了什麼 serial 呼叫前：顯式 null 選擇地面而不是遺失容器。

## 傳回值

Integer - 找到的項目 max(1, Amount) 的總和；每個 Mobile 加 1。 0 沒有匹配項。這是單位數，不是堆疊數。 FindItem、FindCount、FindFullQuantity、GetFoundItems同時更新。

## 行為

- Count，帶有一兩個參數，搜尋 self 擁有的物品，包括設備和嵌套包。 CountGround 始終搜尋土地，包括匹配 Mobile，但不包括 self。
- Count(type,color,serial) 繞過嵌套袋，CountEx(type,color,serial) - 僅直接內容。限制 FindDistance/FindVertical 適用於土地； Ignore 適用於找到的物件。
- 結果取決於已收到的容器中的內容。沒有自動開啟或伺服器請求完整庫存。
- 其中，Basic CountEx 以與 Count 相同的方式取代整體搜尋結果。這與恢復搜尋欄位的 Stealth CountEx 幫助不同。如果仍需要舊的 ID 數組，請在計數前儲存 UO.GetFoundItems()。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. Count

執行搜尋並彙總找到的項目的單位。 Count，帶有一兩個參數，搜尋 self 擁有的物品，包括設備和嵌套包。 CountGround 始終搜尋土地，包括匹配 Mobile，但不包括 self。 Count(type,color,serial) 繞過嵌套袋，CountEx(type,color,serial) - 僅直接內容。 FindDistance/FindVertical 限制適用於土地； Ignore 適用於找到的物件。結果取決於已收到的容器中的內容。沒有自動開啟或伺服器請求完整庫存。其中，Basic CountEx 以與 Count 相同的方式取代整體搜尋結果。這與恢復搜尋欄位的 Stealth CountEx 幫助不同。如果仍需要舊的 ID 數組，請在計數前儲存 UO.GetFoundItems()。

```csharp
public int Count(InjectionValue type) 
            => Count(ResolveType(type), -1, -1);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `Count`.

#### 2. Count

`Count` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public int Count(InjectionValue type, InjectionValue color) 
            => Count(ResolveType(type), NumberConversions.ToInt(color), 0);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `Count`.

#### 3. Count

`Count` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public int Count(InjectionValue type, InjectionValue color, InjectionValue container)
            => Count(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `Count`.

#### 4. Count

`Count` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。此階段稱為`Count`。

```csharp
public int Count(int type, int color, int container)
            => bridge.Count(type, color, container);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `Count`.

#### 5. Count

`Count` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。 `FindDistance` 的狀態被讀取或改變。

```csharp
public int Count(int type, int color, int containerId)
        {
            FindType(type, color, containerId, State.FindDistance, true);
            return _findFullQuantity;
        }
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `Count`.

外部指令的結果：Integer - 找到的項目max(1, Amount)的總和；每個 Mobile 新增 1。 0 沒有匹配項。這是單位數，不是堆疊數。 FindItem、FindCount、FindFullQuantity、GetFoundItems同時更新。


## 範例

### 計算黃金單位

```vb
# 計算黃金單位
#
# 執行搜尋並彙總找到的項目的單位。
#
# Integer - 找到的項目 max(1, Amount) 的總和；每個 Mobile 加 1。 0 沒有匹配項。這是單位數，不是堆疊數。
# FindItem、FindCount、FindFullQuantity、GetFoundItems同時更新。

SUB Main()
    # type=0x0EED，color=-1。區域－背包；考慮遞歸性 Count/CountEx 的差異。
    # 一堆 1000 將給出 units=1000，而不是 1。

    # type=0x0EED，color=-1。區域－背包；考慮遞歸性 Count/CountEx 的差異。
    VAR units = UO.Count(0x0EED, -1, 'backpack')
    UO.Print('Units: ' + STR(units))
END SUB
```

**參數與執行說明:**

- type=0x0EED，color=-1。區域－背包；考慮遞歸性 Count/CountEx 的差異。
- 一堆 1000 將給出 units=1000，而不是 1。

### 分別顯示物體的單位和數量

```vb
# 分別顯示物體的單位和數量
#
# 執行搜尋並彙總找到的項目的單位。
#
# Integer - 找到的項目 max(1, Amount) 的總和；每個 Mobile 加 1。 0 沒有匹配項。這是單位數，不是堆疊數。
# FindItem、FindCount、FindFullQuantity、GetFoundItems同時更新。

SUB Main()
    # FindCount 在 Count 之後立即讀取，然後再進行另一次搜尋。
    # 兩堆 50 產生 2 items 和 100 units。

    # FindCount 在 Count 之後立即讀取，然後再進行另一次搜尋。
    VAR units = UO.Count(0x0EED, -1, 'backpack')
    VAR items = UO.FindCount()
    UO.Print(STR(items) + ' items, ' + STR(units) + ' units')
END SUB
```

**參數與執行說明:**

- FindCount 在 Count 之後立即讀取，然後再進行另一次搜尋。
- 兩堆 50 產生 2 items 和 100 units。

### 僅當數量足夠時才繼續

```vb
# 僅當數量足夠時才繼續
#
# 執行搜尋並彙總找到的項目的單位。
#
# Integer - 找到的項目 max(1, Amount) 的總和；每個 Mobile 加 1。 0 沒有匹配項。這是單位數，不是堆疊數。
# FindItem、FindCount、FindFullQuantity、GetFoundItems同時更新。

SUB Main()
    # 100 是本範例中的單位閾值。
    # 這是快照檢查，而不是專案預訂。審核和轉移之間的數量可能會發生變化。

    # 100 是本範例中的單位閾值。
    VAR units = UO.Count(0x0EED, -1, 'backpack')
    IF units >= 100 THEN
        UO.Print('Enough units known to the client')
    ELSE
        UO.Print('Not enough known units')
    END IF
END SUB
```

**參數與執行說明:**

- 100 是本範例中的單位閾值。
- 這是快照檢查，而不是專案預訂。審核和轉移之間的數量可能會發生變化。

---

[ru](API-UO-Count) · [en](API-UO-Count-en) · [uk](API-UO-Count-uk) · [de](API-UO-Count-de) · [fr](API-UO-Count-fr) · [it](API-UO-Count-it) · [es](API-UO-Count-es) · [zh-tw](API-UO-Count-zh-tw) · [ja](API-UO-Count-ja) · [ko](API-UO-Count-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
