# UO.Drop

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

執行指定物品的完整傳送，預設傳送到角色下方的地面。

## 完整語法

```text
UO.Drop(ObjID:Any, Count:Any, X:Any, Y:Any, Z:Any) -> Any
UO.Drop(object:Any) -> Integer
UO.Drop(object:Any, count:Any) -> Integer
UO.Drop(object:Any, count:Any, destination:Any) -> Integer
```

## 參數

- `object` — Serial 特定項目/字元：數字， hex/十進位字串， self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus 或已儲存的名稱 AddObject。這不是 type。該物件必須已載入；行動前檢查 Exists.
- `ObjID` — Serial 特定項目/字元：數字， hex/十進位字串， self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus 或已儲存的名稱 AddObject。這不是 type。該物件必須已載入；行動前檢查 Exists.
- `count` — 一堆內的單元數。 0或負值表示整個堆疊；積極的一面受到可用數量的限制。限制 MassMove 的不是堆疊數量。簡而言之，沒有 count 等於 0。
- `Count` — 一堆內的單元數。 0或負值表示整個堆疊；積極的一面受到可用數量的限制。限制 MassMove 的不是堆疊數量。簡而言之，沒有 count 等於 0。
- `destination` — 僅在具有三個參數的形式中：Serial 容器或集名稱 AddObject；backpack/self/my選擇帶背包，receiving/catchbag - SetCatchBag，以及不含背包。 lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus 在解析到正確的容器時有效。 ground或0明確選擇陸地；-1是先前的背包選擇器。未知或未指定的名稱會在捕獲項目之前導致錯誤。如果沒有目的地參數，則使用背包。
- `X` — 僅採用五個參數形式：世界 X 地球上的目的地。
- `Y` — 五參數形式的世界 Y。
- `Z` — 五參數形式的世界高度。

## 傳回值

Integer 1 - 完整的轉帳請求已被用戶端接受；0 - 失敗。五參數相容形式的元資料為 Any，但實際上也回傳 Integer 1/0。這不是對先前使用的 DragItem 的重置：使用 DropItem 進行重置。

這是邏輯結果：1 = TRUE，0 = FALSE。以 VAR result = command(...) 儲存後，可用 IF result = TRUE THEN 或 IF result = 1 THEN；否定結果用 IF result = FALSE THEN 或 IF result = 0 THEN。TRUE/FALSE 不加引號。只呼叫一次並儲存結果；重複呼叫可能再次執行動作或讀取已變更的狀態。

## 行為

- 帶有 1、2、3 和 5 參數的註冊形式。不存在具有四個參數的形式。
- Drop(item) 將整堆轉移到下面的地面； Drop(item,count) 指明單位； Drop(item,count,destination）容器允許。
- Drop(item,count,X,Y,Z) 總是表示土地。對於具有 Gump 座標的容器，請使用 MoveItem。
- 解除限制、DropCheckCoord 和伺服器檢查適用。團隊不會等待單獨的交付確認。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteLegacyManualAlias

執行指定物品的完整傳送，預設傳送到角色下方的地面。註冊表格 1, 2, 3 和 5 論據。不存在具有四個參數的形式。 Drop(item) 將整堆轉移到下面的地面； Drop(item,count) 指明單位； Drop(item,count,destination）容器允許。 Drop(item,count,X,Y,Z) 始終表示地球。對於具有 Gump 座標的容器，請使用 MoveItem。電梯限制適用 DropCheckCoord 和伺服器檢查。團隊不會等待單獨的交付確認。

```csharp
case "drop":
                    if (arguments.Length > 0)
                        return new InjectionValue(MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, arguments.Length > 2 ? arguments[2] : new InjectionValue("ground")));
                    return InjectionValue.False;
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteLegacyManualAlias`.

#### 2. ExecuteClientApiCompatibility

`ExecuteClientApiCompatibility` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
case "drop": return new InjectionValue(MoveItemChecked(Arg(0), Arg(1), 0, Arg(2), Arg(3), Arg(4)) ? 1 : 0);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 3. MoveItemChecked

`MoveItemChecked` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。此階段呼叫`GetX`、`GetY`、`MoveItem`。 `DropCheckCoord` 的狀態被讀取或改變。

```csharp
private bool MoveItemChecked(int id, int amount, int targetContainer, int x, int y, int z)
        {
            if (id == 0)
                return false;
            if (targetContainer == 0 && state.DropCheckCoord != 0)
            {
                int playerX = bridge.GetX(bridge.Self);
                int playerY = bridge.GetY(bridge.Self);
                if (Math.Max(Math.Abs(x - playerX), Math.Abs(y - playerY)) > 2)
                {
                    SystemMessage("Drop cancelled: destination is more than 2 tiles away (DropCheckCoord is enabled).");
                    return false;
                }
            }

            return bridge.MoveItem(id, amount, targetContainer, x, y, z) != 0;
        }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `MoveItemChecked`.

#### 4. GetX

`GetX` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetX`.

#### 5. GetY

`GetY` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetY`.

#### 6. MoveItem

`MoveItem` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
return MoveItem(id, amount, destination);
        }
        public int MoveItem(int id, int amount, int targetContainerId)
        {
            bool moved = Invoke(() =>
            {
                // Keep the implicit grab-bag default for bridge callers, but never
                // silently redirect an explicitly requested missing destination.
                int destination = targetContainerId;
                if (destination == 0)
                    destination = (int)(ProfileManager.CurrentProfile?.GrabBagSerial ?? 0);
                if (destination == 0)
                    destination = (int)(_world.Player?.FindItemByLayer(Layer.Backpack)?.Serial ?? 0);
                return destination != 0 && TryMoveItemRequest(id, amount, destination, -1, -1, 0);
            }
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `MoveItem`.

#### 7. MoveItem

`MoveItem` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。 `GrabDelay` 的狀態被讀取或改變。

```csharp
public int MoveItem(int id, int amount, int targetContainerId)
        {
            bool moved = Invoke(() =>
            {
                // Keep the implicit grab-bag default for bridge callers, but never
                // silently redirect an explicitly requested missing destination.
                int destination = targetContainerId;
                if (destination == 0)
                    destination = (int)(ProfileManager.CurrentProfile?.GrabBagSerial ?? 0);
                if (destination == 0)
                    destination = (int)(_world.Player?.FindItemByLayer(Layer.Backpack)?.Serial ?? 0);
                return destination != 0 && TryMoveItemRequest(id, amount, destination, -1, -1, 0);
            });
            if (moved && State.GrabDelay > 0)
            {
                Wait(State.GrabDelay);
            }
            return moved ? 1 : 0;
        }
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `MoveItem`.

#### 8. MoveItem

`MoveItem` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。 `GrabDelay` 的狀態被讀取或改變。

```csharp
public int MoveItem(int id, int amount, int targetContainerId, int x, int y, int z)
        {
            bool moved = Invoke(() => TryMoveItemRequest(id, amount, targetContainerId, x, y, z));
            if (moved && State.GrabDelay > 0)
            {
                Wait(State.GrabDelay);
            }
            return moved ? 1 : 0;
        }
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `MoveItem`.

外部指令的結果：Integer 1 - 完整的傳輸請求被客戶端接受；0 - 失敗。五參數相容形式的元資料為 Any，但實際上也回傳 Integer 1/0。這不是對先前使用的 DragItem 的重置：使用 DropItem 進行重置。


## 範例

### 整個堆疊都在你的腳下

```vb
# 整個堆疊都在你的腳下
#
# 執行指定物品的完整傳送，預設傳送到角色下方的地面。
#
# Integer 1 - 完整的轉帳請求已被用戶端接受；0 - 失敗。五參數相容形式的元資料為 Any，但實際上也回傳 Integer 1/0。這不是對先前使用的 DragItem
# 的重置：使用 DropItem 進行重置。
#
# 這是邏輯結果：1 = TRUE，0 = FALSE。以 VAR result = command(...) 儲存後，可用 IF result = TRUE THEN 或 IF result
# = 1 THEN；否定結果用 IF result = FALSE THEN 或 IF result = 0 THEN。TRUE/FALSE
# 不加引號。只呼叫一次並儲存結果；重複呼叫可能再次執行動作或讀取已變更的狀態。

SUB Main()
    # object=loot 通過 AddObject，預設情況下 count=0。
    # 目的地 - 角色目前在地面上的位置。

    # object=loot 通過 AddObject，預設情況下 count=0。
    VAR ok = UO.Drop('loot')
END SUB
```

**參數與執行說明:**

- object=loot 通過 AddObject，預設情況下 count=0。
- 目的地 - 角色目前在地面上的位置。

### 背包裡有五個單位

```vb
# 背包裡有五個單位
#
# 執行指定物品的完整傳送，預設傳送到角色下方的地面。
#
# Integer 1 - 完整的轉帳請求已被用戶端接受；0 - 失敗。五參數相容形式的元資料為 Any，但實際上也回傳 Integer 1/0。這不是對先前使用的 DragItem
# 的重置：使用 DropItem 進行重置。
#
# 這是邏輯結果：1 = TRUE，0 = FALSE。以 VAR result = command(...) 儲存後，可用 IF result = TRUE THEN 或 IF result
# = 1 THEN；否定結果用 IF result = FALSE THEN 或 IF result = 0 THEN。TRUE/FALSE
# 不加引號。只呼叫一次並儲存結果；重複呼叫可能再次執行動作或讀取已變更的狀態。

SUB Main()
    # count=5 一堆；destination=backpack。
    # 這裡的第三個參數是一個容器，而不是 X。

    # count=5 一堆；destination=backpack。
    VAR ok = UO.Drop('loot', 5, 'backpack')
END SUB
```

**參數與執行說明:**

- count=5 一堆；destination=backpack。
- 這裡的第三個參數是一個容器，而不是 X。

### 地面上有一個清晰的點

```vb
# 地面上有一個清晰的點
#
# 執行指定物品的完整傳送，預設傳送到角色下方的地面。
#
# Integer 1 - 完整的轉帳請求已被用戶端接受；0 - 失敗。五參數相容形式的元資料為 Any，但實際上也回傳 Integer 1/0。這不是對先前使用的 DragItem
# 的重置：使用 DropItem 進行重置。
#
# 這是邏輯結果：1 = TRUE，0 = FALSE。以 VAR result = command(...) 儲存後，可用 IF result = TRUE THEN 或 IF result
# = 1 THEN；否定結果用 IF result = FALSE THEN 或 IF result = 0 THEN。TRUE/FALSE
# 不加引號。只呼叫一次並儲存結果；重複呼叫可能再次執行動作或讀取已變更的狀態。

SUB Main()
    # ObjID 替換成你的 serial; Count=0 整個堆疊； X/Y/Z=1445/1690/0.
    # 對於這種形式，第三個值是 X。不需要初步的 Drag。

    # ObjID 替換成你的 serial; Count=0 整個堆疊； X/Y/Z=1445/1690/0.
    VAR ok = UO.Drop(0x40001234, 0, 1445, 1690, 0)
END SUB
```

**參數與執行說明:**

- ObjID 替換成你的 serial; Count=0 整個堆疊； X/Y/Z=1445/1690/0.
- 對於這種形式，第三個值是 X。不需要初步的 Drag。

---

[ru](API-UO-Drop) · [en](API-UO-Drop-en) · [uk](API-UO-Drop-uk) · [de](API-UO-Drop-de) · [fr](API-UO-Drop-fr) · [it](API-UO-Drop-it) · [es](API-UO-Drop-es) · [zh-tw](API-UO-Drop-zh-tw) · [ja](API-UO-Drop-ja) · [ko](API-UO-Drop-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
