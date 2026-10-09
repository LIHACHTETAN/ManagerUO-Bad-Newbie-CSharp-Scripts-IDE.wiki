# UO.DropItem

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

重置先前由 Drag/DragItem 在同一 runtime 中成功取得的項目。

## 完整語法

```text
UO.DropItem(MoveIntoID:Any, X:Any, Y:Any, Z:Any) -> Any
```

## 參數

- `MoveIntoID` — 目的地 Serial、backpack 或設定名稱 AddObject。數字0的意思是地球。使用 backpack 而不是 self：此低階參數將 self 解析為 serial 字元。
- `X` — 對於容器 - 位於 Gump 內的位置（自動為 -1/65535）；為了地球-世界X。
- `Y` — 對於容器 - 位於 Gump 內的位置（自動為 -1/65535）；為了地球-世界Y。
- `Z` — 跌落高度；在貨櫃內通常為0，在地面上實際點為Z。

## 傳回值

Integer 1——重設已發送，遊標標記為Dropped；0 - 沒有成功的 DragItem，遊標已更改/不可用，或分配無效。 Any 相容性元資料不會變更此結果。這不是數量或 serial。

這是邏輯結果：1 = TRUE，0 = FALSE。以 VAR result = command(...) 儲存後，可用 IF result = TRUE THEN 或 IF result = 1 THEN；否定結果用 IF result = FALSE THEN 或 IF result = 0 THEN。TRUE/FALSE 不加引號。只呼叫一次並儲存結果；重複呼叫可能再次執行動作或讀取已變更的狀態。

## 行為

- 所有四個參數都是必需的。此選項不會重新取得該項目； Drop 和 MoveItem 在 serial 上執行完整的傳輸。
- 經檢查，所持有的正是該runtime所記憶的對象。他人拿取或用手拿取的物品不應意外掉落。
- 發送後，捕獲記憶體被清除。設定 GrabDelay 會新增暫停至腳本流。返回後伺服器可能會發生故障。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteClientApiCompatibility

重置先前由 Drag/DragItem 在同一 runtime 中成功取得的項目。此階段稱為`DropDraggedItem`。所有四個參數都是必需的。此選項不會重新取得該專案；Drop和MoveItem在serial上執行完整的傳輸。確認所持有的正是該runtime所記憶的物體。他人拿取或用手拿取的物品不應意外掉落。發送後，捕獲記憶體被清除。安裝的 GrabDelay 在腳本流中新增了暫停。返回後伺服器可能會發生故障。

```csharp
case "dropitem": return new InjectionValue(bridge.DropDraggedItem(Arg(0), Arg(1), Arg(2), Arg(3)));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. DropDraggedItem

`DropDraggedItem` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。此階段稱為`Get`。 `GrabDelay`的狀態被讀取或改變。

```csharp
public int DropDraggedItem(int targetContainerId, int x, int y, int z)
        {
            int item = _draggedItem;
            if (item == 0)
            {
                Error("UO.DropItem: DragItem must successfully pick up an item first.");
                return 0;
            }
            bool dropped = Invoke(() =>
            {
                var hold = Client.UO?.World?.ItemHold;
                if (hold == null || !hold.Enabled || hold.Serial != (uint)item || hold.IsFixedPosition
                    || targetContainerId == item
                    || (targetContainerId > 0 && _world.Get((uint)targetContainerId) == null))
                    return false;
                GameActions.DropItem((uint)item, x, y, z, (uint)Math.Max(0, targetContainerId));
                return hold.Dropped;
            });
            if (dropped) _draggedItem = 0;
            if (dropped && State.GrabDelay > 0)
                Wait(State.GrabDelay);
            return dropped ? 1 : 0;
        }
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `DropDraggedItem`.

外部指令結果：Integer 1－傳送重位，遊標標記為Dropped；0 - 沒有成功的 DragItem，遊標已變更/不可用，或指派無效。 Any 相容性元資料不會變更此結果。這不是數量或 serial。


## 範例

### 自動放入背包

```vb
# 自動放入背包
#
# 重置先前由 Drag/DragItem 在同一 runtime 中成功取得的項目。
#
# Integer 1——重設已發送，遊標標記為Dropped；0 - 沒有成功的 DragItem，遊標已更改/不可用，或分配無效。 Any 相容性元資料不會變更此結果。這不是數量或
# serial。
#
# 這是邏輯結果：1 = TRUE，0 = FALSE。以 VAR result = command(...) 儲存後，可用 IF result = TRUE THEN 或 IF result
# = 1 THEN；否定結果用 IF result = FALSE THEN 或 IF result = 0 THEN。TRUE/FALSE
# 不加引號。只呼叫一次並儲存結果；重複呼叫可能再次執行動作或讀取已變更的狀態。

SUB Main()
    # MoveIntoID=backpack, X/Y=-1, Z=0.
    # 釋放前會驗證成功捕獲。

    # MoveIntoID=backpack, X/Y=-1, Z=0.
    IF UO.DragItem('loot', 0) THEN
        VAR ok = UO.DropItem('backpack', -1, -1, 0)
    END IF
END SUB
```

**參數與執行說明:**

- MoveIntoID=backpack, X/Y=-1, Z=0.
- 釋放前會驗證成功捕獲。

### 胸腔內的空間

```vb
# 胸腔內的空間
#
# 重置先前由 Drag/DragItem 在同一 runtime 中成功取得的項目。
#
# Integer 1——重設已發送，遊標標記為Dropped；0 - 沒有成功的 DragItem，遊標已更改/不可用，或分配無效。 Any 相容性元資料不會變更此結果。這不是數量或
# serial。
#
# 這是邏輯結果：1 = TRUE，0 = FALSE。以 VAR result = command(...) 儲存後，可用 IF result = TRUE THEN 或 IF result
# = 1 THEN；否定結果用 IF result = FALSE THEN 或 IF result = 0 THEN。TRUE/FALSE
# 不加引號。只呼叫一次並儲存結果；重複呼叫可能再次執行動作或讀取已變更的狀態。

SUB Main()
    # chest 透過 AddObject 指定。 X=60/Y=70 - 他的阿甘中的座標。
    # amount=10指的是Drag，DropItem沒有自己的數量。

    # chest 透過 AddObject 指定。 X=60/Y=70 - 他的阿甘中的座標。
    IF UO.Drag('loot', 10) THEN
        VAR ok = UO.DropItem('chest', 60, 70, 0)
    END IF
END SUB
```

**參數與執行說明:**

- chest 透過 AddObject 指定。 X=60/Y=70 - 他的阿甘中的座標。
- amount=10指的是Drag，DropItem沒有自己的數量。

### 放在角色下方的地面上

```vb
# 放在角色下方的地面上
#
# 重置先前由 Drag/DragItem 在同一 runtime 中成功取得的項目。
#
# Integer 1——重設已發送，遊標標記為Dropped；0 - 沒有成功的 DragItem，遊標已更改/不可用，或分配無效。 Any 相容性元資料不會變更此結果。這不是數量或
# serial。
#
# 這是邏輯結果：1 = TRUE，0 = FALSE。以 VAR result = command(...) 儲存後，可用 IF result = TRUE THEN 或 IF result
# = 1 THEN；否定結果用 IF result = FALSE THEN 或 IF result = 0 THEN。TRUE/FALSE
# 不加引號。只呼叫一次並儲存結果；重複呼叫可能再次執行動作或讀取已變更的狀態。

SUB Main()
    # MoveIntoID=0 明確選擇土地。
    # X/Y/Z 是世界點，而不是容器座標。

    # MoveIntoID=0 明確選擇土地。
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    IF UO.DragItem('loot', 0) THEN
        VAR ok = UO.DropItem(0, x, y, z)
    END IF
END SUB
```

**參數與執行說明:**

- MoveIntoID=0 明確選擇土地。
- X/Y/Z 是世界點，而不是容器座標。

---

[ru](API-UO-DropItem) · [en](API-UO-DropItem-en) · [uk](API-UO-DropItem-uk) · [de](API-UO-DropItem-de) · [fr](API-UO-DropItem-fr) · [it](API-UO-DropItem-it) · [es](API-UO-DropItem-es) · [zh-tw](API-UO-DropItem-zh-tw) · [ja](API-UO-DropItem-ja) · [ko](API-UO-DropItem-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
