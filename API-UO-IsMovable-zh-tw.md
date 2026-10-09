# UO.IsMovable

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

根據選擇規則 Classic UO 檢查已知項目的可移植性的本地標誌。

## 完整語法

```text
UO.IsMovable(ObjID:Any) -> Integer
```

## 參數

- `ObjID` — 必需的 serial/ID 具體對象： Integer, hex- 字串或別名 self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse 或姓名 AddObject。這不是 graphic/type。未指定的名稱被解析為 0;沒有新的 target 該命令打不開。

## 傳回值

Integer 1 - 該物品尚未被移除，不是 multi，並且沒有被地面物品的當地重量/Movable 規則阻擋。 Integer 0 - mobile、multi，未知/移除的物品或地面上被阻擋的物品。 1 不保證成功 Drag/MoveItem：範圍、存取、遊標狀態和最終伺服器決策將單獨檢查。

這是邏輯結果：1 = TRUE，0 = FALSE。以 VAR result = command(...) 儲存後，可用 IF result = TRUE THEN 或 IF result = 1 THEN；否定結果用 IF result = FALSE THEN 或 IF result = 0 THEN。TRUE/FALSE 不加引號。只呼叫一次並儲存結果；重複呼叫可能再次執行動作或讀取已變更的狀態。

## 行為

- 讀取本機用戶端模型；無需向伺服器發出請求，無需等待或移動。
- 結果指的是閱讀的那一刻。在 WAIT 或其他操作之後，物件及其標誌可能會變更。
- 在地面上，當某個項目的記錄權重 tiledata 大於 90 並且缺少伺服器標誌 Movable 時，該項目被視為已鎖定。重量 90 及以下不需要此標誌。
- 在貨櫃內，阻擋地面物品的規則不適用。 tiledata的體重在這裡是服務屬性，而不是GetQuantity，也不是角色的當前體重。
- 其他客戶文件可能有不同的重量描述。此客戶端的實際規則 GameActions.PickUp 描述如下。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

根據選擇規則 Classic UO 檢查已知項目的可移植性的本地標誌。

報名表：
```text
UO.IsMovable(ObjID:Any) -> Integer
```

讀取本機用戶端模型；無需向伺服器發出請求，無需等待或移動。

測試片段C#：
```csharp
case "ismovable": return new InjectionValue(bridge.IsMovable(Arg(0)));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. IsMovable

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

結果指的是閱讀的那一刻。在 WAIT 或其他操作之後，物件及其標誌可能會變更。

測試片段C#：
```csharp
public int IsMovable(int id) => Invoke(() =>
            _world.Items.Get(unchecked((uint)id)) is Item item
            && !item.IsDestroyed && !item.IsMulti
            && (!item.OnGround || !item.IsLocked) ? 1 : 0);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `IsMovable`.

Integer 1 - 該物品尚未被移除，不是 multi，並且沒有被地面物品的當地重量/Movable 規則阻擋。 Integer 0 - mobile、multi，未知/移除的物品或地面上被阻擋的物品。 1 不保證成功 Drag/MoveItem：範圍、存取、遊標狀態和最終伺服器決策將單獨檢查。


## 範例

### 檢查最後一項而不移動它

```vb
# 檢查最後一項而不移動它
#
# 根據選擇規則 Classic UO 檢查已知項目的可移植性的本地標誌。
#
# Integer 1 - 此項目未刪除，未被 multi 且未被本地權重規則/Movable 阻止
# 地面上的物體。 Integer 0 - mobile、multi、未知/已刪除的項目或
# 地面上有物體被擋住。 1不保證成功 Drag/MoveItem：範圍、存取、
# 遊標狀態和伺服器的最終決定是分開檢查的。

SUB Main()
    # item - 最後使用的項目的 serial。數字 movable 不是其數量。
    # 此範例不會取得任何內容，也不會將任何內容傳送到伺服器。

    VAR item = UO.GetSerial('lastobject')
    VAR movable = UO.IsMovable(item)
    UO.Print('Locally movable 1/0: ' + STR(movable))
END SUB
```

**參數與執行說明:**

- item - 最後使用的項目的 serial。數字 movable 不是其數量。
- 此範例不會取得任何內容，也不會將任何內容傳送到伺服器。

### 分別估計符號和距離

```vb
# 分別估計符號和距離
#
# 根據選擇規則 Classic UO 檢查已知項目的可移植性的本地標誌。
#
# Integer 1 - 此項目未刪除，未被 multi 且未被本地權重規則/Movable 阻止
# 地面上的物體。 Integer 0 - mobile、multi、未知/已刪除的項目或
# 地面上有物體被擋住。 1不保證成功 Drag/MoveItem：範圍、存取、
# 遊標狀態和伺服器的最終決定是分開檢查的。

SUB Main()
    # 對於地面上的物體，GetDistance 顯示客戶的已知範圍。
    # 即使使用 movable=1，物件也可能離得太遠。陽性結果並不
    # 伺服器允許傳輸。

    VAR item = UO.GetSerial('lasttarget')
    IF UO.Exists(item) THEN
        VAR movable = UO.IsMovable(item)
        VAR distance = UO.GetDistance(item)
        UO.Print('Movable: ' + STR(movable))
        UO.Print('Distance: ' + STR(distance))
    END IF
END SUB
```

**參數與執行說明:**

- 對於地面上的物體，GetDistance 顯示客戶的已知範圍。
- 即使使用 movable=1，該物件也可能離得太遠。肯定結果並不表示伺服器允許傳輸。

### 檢查整個找到的堆疊

```vb
# 檢查整個找到的堆疊
#
# 根據選擇規則 Classic UO 檢查已知項目的可移植性的本地標誌。
#
# Integer 1 - 此項目未刪除，未被 multi 且未被本地權重規則/Movable 阻止
# 地面上的物體。 Integer 0 - mobile、multi、未知/已刪除的項目或
# 地面上有物體被擋住。 1不保證成功 Drag/MoveItem：範圍、存取、
# 遊標狀態和伺服器的最終決定是分開檢查的。

SUB Main()
    # FindType選擇背包中任意顏色的一個serial金色。
    # IsMovable 檢查整個專案。 GetQuantity分別讀取個數；結果
    # IsMovable 不會取代該計數器。

    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    IF item <> '' THEN
        IF UO.IsMovable(item) THEN
            VAR units = UO.GetQuantity(item)
            UO.Print('Selected stack units: ' + STR(units))
        END IF
    END IF
END SUB
```

**參數與執行說明:**

- FindType選擇背包中任意顏色的一個serial金色。
- IsMovable 檢查整個專案。 GetQuantity分別讀取個數；結果 IsMovable 不會取代該計數器。

---

[ru](API-UO-IsMovable) · [en](API-UO-IsMovable-en) · [uk](API-UO-IsMovable-uk) · [de](API-UO-IsMovable-de) · [fr](API-UO-IsMovable-fr) · [it](API-UO-IsMovable-it) · [es](API-UO-IsMovable-es) · [zh-tw](API-UO-IsMovable-zh-tw) · [ja](API-UO-IsMovable-ja) · [ko](API-UO-IsMovable-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
