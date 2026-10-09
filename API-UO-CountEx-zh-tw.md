# UO.CountEx

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

執行搜尋並彙總找到的項目的單位。

## 完整語法

```text
UO.CountEx(ObjType:Any, Color:Any, Container:Any) -> Integer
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

#### 1. ExecuteClientApiCompatibility

執行搜尋並彙總找到的項目的單位。此階段呼叫`FindType`、`FindFullQuantity`。 Count，帶有一兩個參數，搜尋 self 擁有的物品，包括設備和嵌套包。 CountGround 始終搜尋土地，包括匹配 Mobile，但不包括 self。 Count(type,color,serial) 繞過嵌套袋，CountEx(type,color,serial) - 僅直接內容。 FindDistance/FindVertical 限制適用於陸地； Ignore 適用於找到的物件。結果取決於已收到的容器中的內容。沒有自動開啟或伺服器請求完整庫存。在這個Basic中，CountEx以與Count相同的方式取代整體搜尋結果。這與恢復搜尋欄位的 Stealth CountEx 說明不同。如果仍需要舊的 ID 數組，請在計數前儲存 UO.GetFoundItems()。

```csharp
case "countex":
                    bridge.FindType(ResolveType(arguments[0]), Arg(1), StealthContainer(2), -1, false);
                    return new InjectionValue(bridge.FindFullQuantity());
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. ResolveType

`ResolveType` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
private int ResolveType(string type) => ResolveType(new InjectionValue(type));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ResolveType`.

#### 3. ResolveType

`ResolveType` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。 `Types` 的狀態被讀取或改變。

```csharp
private int ResolveType(InjectionValue type)
        {
            if (type.Kind == InjectionValueKind.String && state.Types.TryGet(type.String, out int graphic))
                return graphic;
            return NumberConversions.ToInt(type);
        }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ResolveType`.

#### 4. ResolveType

`ResolveType` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。此階段呼叫`IsTargeting`、`GetWaitTargetQueue`、`CancelTarget`。

```csharp
targetTypeValue,
                ResolveType(type),
                NumberConversions.ToInt(x),
                NumberConversions.ToInt(y),
                NumberConversions.ToInt(z)
            );
        }

        public int IsTargeting() => bridge.IsTargeting();

        public void CancelTarget()
        {
            var waitTargetQueue = bridge.GetWaitTargetQueue();
            if (waitTargetQueue.Length > 0 || bridge.IsTargeting() != 0)
            {
                bridge.CancelTarget();
                SystemMessage("Targeting cancelled");
            }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ResolveType`.

#### 5. FindType

`FindType` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。 `IgnoreTypeLists`、`SelectedIgnoreList` 的狀態被讀取或改變。

```csharp
public int FindType(int type, int color, int containerId, int range, bool recursive)
        {
            return Invoke(() =>
            {
                ResetFindResults();
                IgnoreTypeFilter ignoredTypes = State.IgnoreTypeLists.FilterFor(State.SelectedIgnoreList);
                int effectiveRange = ResolveFindRange(range);

                foreach (Item item in _world.Items.Values)
                {
                    if (!MatchesFindIdentity(item, type, color, ignoredTypes)
                        || !MatchesFindContainer(item, containerId, effectiveRange, recursive))
                    {
                        continue;
                    }

                    RegisterFound(item);
                }

                // Mobiles (players, NPCs and monsters) live in World.Mobiles rather
                // than World.Items. Basic treats a mobile as a ground/world object,
                // so include it whenever FindType searches the ground.
                if (IsGroundFindContainer(containerId))
                {
                    foreach (Mobile mobile in _world.Mobiles.Values)
                    {
                        if (!MatchesFindMobile(mobile, type, color, effectiveRange, ignoredTypes))
                        {
                            continue;
                        }

                        RegisterFound(mobile);
                    }
                }

                return _findItem;
            });
        }
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `FindType`.

#### 6. FindFullQuantity

`FindFullQuantity` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public int FindFullQuantity() => _findFullQuantity;
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `FindFullQuantity`.

#### 7. IsTargeting

`IsTargeting` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public int IsTargeting() => Invoke(() => _world.TargetManager.IsTargeting ? 1 : 0);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `IsTargeting`.

#### 8. GetWaitTargetQueue

`GetWaitTargetQueue` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。此階段稱為`GetPendingTargetSerials`。

```csharp
public int[] GetWaitTargetQueue() => _manager.GetPendingTargetSerials();
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetWaitTargetQueue`.

#### 9. CancelTarget

`CancelTarget` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。此階段稱為`ClearPendingTargets`。

```csharp
public void CancelTarget() => Invoke(() =>
        {
            _manager.ClearPendingTargets();
            _world.TargetManager.CancelTarget();
        });
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `CancelTarget`.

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
    VAR units = UO.CountEx(0x0EED, -1, 'backpack')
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
    VAR units = UO.CountEx(0x0EED, -1, 'backpack')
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
    VAR units = UO.CountEx(0x0EED, -1, 'backpack')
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

[ru](API-UO-CountEx) · [en](API-UO-CountEx-en) · [uk](API-UO-CountEx-uk) · [de](API-UO-CountEx-de) · [fr](API-UO-CountEx-fr) · [it](API-UO-CountEx-it) · [es](API-UO-CountEx-es) · [zh-tw](API-UO-CountEx-zh-tw) · [ja](API-UO-CountEx-ja) · [ko](API-UO-CountEx-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
