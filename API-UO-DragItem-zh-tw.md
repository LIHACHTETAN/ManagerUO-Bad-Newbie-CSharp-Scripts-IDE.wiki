# UO.DragItem

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

拿起一個特定的項目並記住它為 DropItem 這個 runtime。

## 完整語法

```text
UO.DragItem(ObjID:Any, Count:Any) -> Any
```

## 參數

- `ObjID` — Serial 特定項目/字元：數字， hex/十進位字串， self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus 或已儲存的名稱 AddObject。這不是 type。該物件必須已載入；行動前檢查 Exists.
- `Count` — 一堆內的單元數。 0或負值表示整個堆疊；積極的一面受到可用數量的限制。限制 MassMove 的不是堆疊數量。

## 傳回值

Integer 1 — 顧客接受上漲；0 - 未找到專案或 PickUp 失敗。 Any 相容性元資料並不意味著任意結果類型。這不是serial。

這是邏輯結果：1 = TRUE，0 = FALSE。以 VAR result = command(...) 儲存後，可用 IF result = TRUE THEN 或 IF result = 1 THEN；否定結果用 IF result = FALSE THEN 或 IF result = 0 THEN。TRUE/FALSE 不加引號。只呼叫一次並儲存結果；重複呼叫可能再次執行動作或讀取已變更的狀態。

## 行為

- 兩個參數都是必需的。沒有內建的等待確認；形式 Drag(id,amount,timeout) 增加了本地 Picking 的期望。
- 成功捕獲後，完成動作DropItem。滑鼠手動拾取的項目不會設定給定 runtime 的 DragItem 記憶體。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteClientApiCompatibility

拿起一個特定的項目並記住它為 DropItem 這個 runtime。此階段稱為`DragItem`。兩個參數都是必需的。沒有內建的等待確認；形式 Drag(id,amount,timeout) 增加了本地 Picking 的期望。成功捕捉後，完成動作DropItem。滑鼠手動拾取的項目不會設定給定 runtime 的 DragItem 記憶體。

```csharp
case "dragitem": return new InjectionValue(bridge.DragItem(Arg(0), Arg(1)));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. DragItem

`DragItem` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public int DragItem(int id, int amount)
        {
            bool picked = Invoke(() =>
            {
                Item item = _world.Items.Get((uint)id);
                if (item == null) return false;
                ushort moveAmount = amount <= 0 ? item.Amount : (ushort)Math.Min(item.Amount, amount);
                return GameActions.PickUp(_world, item.Serial, 0, 0, moveAmount);
            });
            _draggedItem = picked ? id : 0;
            return picked ? 1 : 0;
        }
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `DragItem`.

外部指令結果：Integer 1－客戶端接受上漲；0 - 未找到專案或 PickUp 失敗。 Any 相容性元資料並不意味著任意結果類型。這不是serial。


## 範例

### 提升整個堆疊

```vb
# 提升整個堆疊
#
# 拿起一個特定的項目並記住它為 DropItem 這個 runtime。
#
# Integer 1 — 顧客接受上漲；0 - 未找到專案或 PickUp 失敗。 Any 相容性元資料並不意味著任意結果類型。這不是serial。
#
# 這是邏輯結果：1 = TRUE，0 = FALSE。以 VAR result = command(...) 儲存後，可用 IF result = TRUE THEN 或 IF result
# = 1 THEN；否定結果用 IF result = FALSE THEN 或 IF result = 0 THEN。TRUE/FALSE
# 不加引號。只呼叫一次並儲存結果；重複呼叫可能再次執行動作或讀取已變更的狀態。

SUB Main()
    # ObjID=loot 到 AddObject、Count=0 - 整個堆疊。
    # 第二隊掉落相同的拾取物品。

    # ObjID=loot 到 AddObject、Count=0 - 整個堆疊。
    IF UO.DragItem('loot', 0) THEN
        VAR ok = UO.DropItem('backpack', -1, -1, 0)
    END IF
END SUB
```

**參數與執行說明:**

- ObjID=loot 到 AddObject、Count=0 - 整個堆疊。
- 第二隊掉落相同的拾取物品。

### 籌集五個單位

```vb
# 籌集五個單位
#
# 拿起一個特定的項目並記住它為 DropItem 這個 runtime。
#
# Integer 1 — 顧客接受上漲；0 - 未找到專案或 PickUp 失敗。 Any 相容性元資料並不意味著任意結果類型。這不是serial。
#
# 這是邏輯結果：1 = TRUE，0 = FALSE。以 VAR result = command(...) 儲存後，可用 IF result = TRUE THEN 或 IF result
# = 1 THEN；否定結果用 IF result = FALSE THEN 或 IF result = 0 THEN。TRUE/FALSE
# 不加引號。只呼叫一次並儲存結果；重複呼叫可能再次執行動作或讀取已變更的狀態。

SUB Main()
    # 將 ObjID 替換為您的 serial。 Count=5 指同一堆堆疊的單元。
    # 44/55位置在背包阿甘內。

    # 將 ObjID 替換為您的 serial。 Count=5 指同一堆堆疊的單元。
    IF UO.DragItem(0x40001234, 5) THEN
        VAR ok = UO.DropItem('backpack', 44, 55, 0)
    END IF
END SUB
```

**參數與執行說明:**

- 將 ObjID 替換為您的 serial。 Count=5 指同一堆堆疊的單元。
- 44/55位置在背包阿甘內。

### 顯示捕獲失敗

```vb
# 顯示捕獲失敗
#
# 拿起一個特定的項目並記住它為 DropItem 這個 runtime。
#
# Integer 1 — 顧客接受上漲；0 - 未找到專案或 PickUp 失敗。 Any 相容性元資料並不意味著任意結果類型。這不是serial。
#
# 這是邏輯結果：1 = TRUE，0 = FALSE。以 VAR result = command(...) 儲存後，可用 IF result = TRUE THEN 或 IF result
# = 1 THEN；否定結果用 IF result = FALSE THEN 或 IF result = 0 THEN。TRUE/FALSE
# 不加引號。只呼叫一次並儲存結果；重複呼叫可能再次執行動作或讀取已變更的狀態。

SUB Main()
    # picked — Integer 1/0.
    # 捕獲失敗後不要呼叫 DropItem：遊標可能屬於另一個活動。

    # picked — Integer 1/0.
    VAR picked = UO.DragItem('loot', 0)
    IF picked = 0 THEN
        UO.Print('Item was not picked up')
    ELSE
        VAR ok = UO.DropItem('backpack', -1, -1, 0)
    END IF
END SUB
```

**參數與執行說明:**

- picked — Integer 1/0.
- 捕獲失敗後不要呼叫 DropItem：遊標可能屬於另一個活動。

---

[ru](API-UO-DragItem) · [en](API-UO-DragItem-en) · [uk](API-UO-DragItem-uk) · [de](API-UO-DragItem-de) · [fr](API-UO-DragItem-fr) · [it](API-UO-DragItem-it) · [es](API-UO-DragItem-es) · [zh-tw](API-UO-DragItem-zh-tw) · [ja](API-UO-DragItem-ja) · [ko](API-UO-DragItem-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
