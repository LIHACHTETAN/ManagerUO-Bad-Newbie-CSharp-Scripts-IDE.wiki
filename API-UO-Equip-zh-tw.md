# UO.Equip

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

將指定物品裝備到自己角色的指定部位。

## 完整語法

```text
UO.Equip(Layer:Any, ObjID:Any) -> Any
UO.Equip(layer:String, id:Integer) -> Integer
UO.Equip(layer:String, id:String) -> Integer
```

## 參數

- `layer` — 部位數字：1 右手、2 左手。Equip/Unequip 也接受 "Rhand" 等名稱；WearItem 使用數字。必須符合物品可穿戴部位，不是 graphic 或 ID。
- `Layer` — 部位數字：1 右手、2 左手。Equip/Unequip 也接受 "Rhand" 等名稱；WearItem 使用數字。必須符合物品可穿戴部位，不是 graphic 或 ID。
- `id` — 已載入物品的 ID：整數、十六進位字串、"lasttarget" 或 AddObject 名稱，不是 type。範例先搜尋 graphic 0x0F5E，再使用找到的 ID。
- `ObjID` — 已載入物品的 ID：整數、十六進位字串、"lasttarget" 或 AddObject 名稱，不是 type。範例先搜尋 graphic 0x0F5E，再使用找到的 ID。

## 傳回值

Integer Boolean：1 = TRUE 表示本機接受，0 = FALSE 表示拒絕。不是伺服器確認、ID 或數量。伺服器可能稍後拒絕，需在回覆後檢查實際裝備。

這是邏輯結果：1 = TRUE，0 = FALSE。以 VAR result = command(...) 儲存後，可用 IF result = TRUE THEN 或 IF result = 1 THEN；否定結果用 IF result = FALSE THEN 或 IF result = 0 THEN。TRUE/FALSE 不加引號。只呼叫一次並儲存結果；重複呼叫可能再次執行動作或讀取已變更的狀態。

## 行為

- 物品必須已載入，拖曳手必須空閒。卸裝需自己真正的背包，不會改用 GrabBag。不存在、已銷毀或不適合的物品會失敗。UnequipItems 不卸別人的裝備。批次不是原子交易。
- EquipItems/UnequipItems 在接受操作後、下一元素前套用 DressSpeed；Disarm/Undress 在每個已佔用部位後套用。接受的卸裝還遵守 DropDelay。其他 runtime 不變；縮短間隔不會繞過伺服器規則。
- 錯誤參數數量、未知部位名稱或無法轉換的值可能引發腳本錯誤，而非回傳 0。裝備快照只含已載入資料。ChangeAndConfirm 使用 layer=1 表示右手；其他物品請傳入實際部位。
- [UO.EquipItems](API-UO-EquipItems-zh-tw) · [UO.UnequipItems](API-UO-UnequipItems-zh-tw) · [UO.DressSpeed](API-UO-DressSpeed-zh-tw) · [UO.DropDelay](API-UO-DropDelay-zh-tw) · [UO.ObjAtLayerEx](API-UO-ObjAtLayerEx-zh-tw)

### 內部函式：從呼叫到結果

Runtime 解析 ID 後呼叫 bridge。物品、部位、擁有者檢查及傳送都在遊戲執行緒完成。EquipItem 讀 ItemData.Layer，GetLayer 仍為目前部位。UnequipExpected 驗證 self 精確 serial 和真正背包。PickUp 失敗不會丟下另一個手持物品。

#### 1. Equip

將指定物品裝備到自己角色的指定部位。

Integer Boolean：1 = TRUE 表示本機接受，0 = FALSE 表示拒絕。不是伺服器確認、ID 或數量。伺服器可能稍後拒絕，需在回覆後檢查實際裝備。

專案原始碼: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 函式 `Equip`.

#### 2. TryEquipItem

Runtime 解析 ID 後呼叫 bridge。物品、部位、擁有者檢查及傳送都在遊戲執行緒完成。EquipItem 讀 ItemData.Layer，GetLayer 仍為目前部位。UnequipExpected 驗證 self 精確 serial 和真正背包。PickUp 失敗不會丟下另一個手持物品。

Integer Boolean：1 = TRUE 表示本機接受，0 = FALSE 表示拒絕。不是伺服器確認、ID 或數量。伺服器可能稍後拒絕，需在回覆後檢查實際裝備。

專案原始碼: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 函式 `TryEquipItem`.

#### 3. PickUp

此呼叫鏈中的 PickUp 接收完整數量，檢查拖曳手、角色狀態及物品，然後傳送拿取請求。一般滑鼠路徑也可能開啟分堆視窗。

C# bool：true 表示本機接受（一般滑鼠路徑也可能開啟分堆視窗），false 表示拒絕；不代表伺服器確認。

專案原始碼: `src/ClassicUO.Client/Game/GameActions.cs`; 函式 `PickUp`.

#### 4. Equip

Equip 檢查手中可裝備物品，傳送裝備請求並設定 ItemHold.Dropped。TryEquipItem 讀取此旗標，產生 UO 命令的結果。

C# void：沒有回傳值。

專案原始碼: `src/ClassicUO.Client/Game/GameActions.cs`; 函式 `Equip`.




## 範例

### Equip — 單一物品或部位

```vb
# Equip — 單一物品或部位
#
# 將指定物品裝備到自己角色的指定部位。
#
# Integer Boolean：1 = TRUE 表示本機接受，0 = FALSE 表示拒絕。不是伺服器確認、ID 或數量。伺服器可能稍後拒絕，需在回覆後檢查實際裝備。
#
# 這是邏輯結果：1 = TRUE，0 = FALSE。以 VAR result = command(...) 儲存後，可用 IF result = TRUE THEN 或 IF result
# = 1 THEN；否定結果用 IF result = FALSE THEN 或 IF result = 0 THEN。TRUE/FALSE
# 不加引號。只呼叫一次並儲存結果；重複呼叫可能再次執行動作或讀取已變更的狀態。

SUB Main()
    # 先在遊戲選取合適物品，lasttarget 是其 ID。Equip/WearItem 的部位 1 需右手武器。Unequip(1) 卸右手；Disarm/Undress
    # 使用固定部位。拒絕後不自動重試。

    VAR item = ASC(UO.GetSerial("lasttarget"), 0)
    IF item = 0 THEN
        RETURN 0
    END IF
    RETURN UO.Equip(1, item)
END SUB
```

**參數與執行說明:**

- 先在遊戲選取合適物品，lasttarget 是其 ID。Equip/WearItem 的部位 1 需右手武器。Unequip(1) 卸右手；Disarm/Undress 使用固定部位。拒絕後不自動重試。

### Equip — 兩個物品與保存的 ID

```vb
# Equip — 兩個物品與保存的 ID
#
# 將指定物品裝備到自己角色的指定部位。
#
# Integer Boolean：1 = TRUE 表示本機接受，0 = FALSE 表示拒絕。不是伺服器確認、ID 或數量。伺服器可能稍後拒絕，需在回覆後檢查實際裝備。
#
# 這是邏輯結果：1 = TRUE，0 = FALSE。以 VAR result = command(...) 儲存後，可用 IF result = TRUE THEN 或 IF result
# = 1 THEN；否定結果用 IF result = FALSE THEN 或 IF result = 0 THEN。TRUE/FALSE
# 不加引號。只呼叫一次並儲存結果；重複呼叫可能再次執行動作或讀取已變更的狀態。

SUB Main()
    # 0x0F5E 是範例劍，0x1B76 是範例盾。FindType 搜尋已載入的背包物品，ASC 轉換十六進位 ID。卸裝則讀取自己的目前部位。缺少必要物品就結束；陣列放兩個
    # ID，每個物品完整移動。

    VAR first = ASC(UO.FindType(0x0F5E, -1, "backpack"), 0)
    VAR second = ASC(UO.FindType(0x1B76, -1, "backpack"), 0)
    IF first = 0 OrElse second = 0 THEN
        RETURN 0
    END IF
    UO.AddObject("saved_first", first)
    UO.AddObject("saved_second", second)
    VAR firstOk = UO.Equip(1, first)
    VAR secondOk = UO.Equip(2, second)
    RETURN firstOk AndAlso secondOk
END SUB
```

**參數與執行說明:**

- 0x0F5E 是範例劍，0x1B76 是範例盾。FindType 搜尋已載入的背包物品，ASC 轉換十六進位 ID。卸裝則讀取自己的目前部位。缺少必要物品就結束；陣列放兩個 ID，每個物品完整移動。

### Equip — 有限等待的完整輔助函式

```vb
# Equip — 有限等待的完整輔助函式
#
# 將指定物品裝備到自己角色的指定部位。
#
# Integer Boolean：1 = TRUE 表示本機接受，0 = FALSE 表示拒絕。不是伺服器確認、ID 或數量。伺服器可能稍後拒絕，需在回覆後檢查實際裝備。
#
# 這是邏輯結果：1 = TRUE，0 = FALSE。以 VAR result = command(...) 儲存後，可用 IF result = TRUE THEN 或 IF result
# = 1 THEN；否定結果用 IF result = FALSE THEN 或 IF result = 0 THEN。TRUE/FALSE
# 不加引號。只呼叫一次並儲存結果；重複呼叫可能再次執行動作或讀取已變更的狀態。

SUB Main()
    # ChangeAndConfirm 只呼叫命令一次，再以 100 毫秒間隔最多檢查 20 次。1 表示觀察到所需狀態，0
    # 表示拒絕或逾時。這是輔助函式結果，不是新的內建命令。操作呼叫本身也可能耗時。

    VAR item = ASC(UO.GetSerial("lasttarget"), 0)
    IF item = 0 THEN
        RETURN 0
    END IF
    RETURN ChangeAndConfirm(1, item)
END SUB

FUNCTION ChangeAndConfirm(layer, item)
    IF item = 0 THEN
        RETURN 0
    END IF
    IF NOT UO.Equip(layer, item) THEN
        RETURN 0
    END IF
    FOR attempt = 1 TO 20
        IF UO.ObjAtLayerEx(layer, UO.Self()) = item THEN
            RETURN 1
        END IF
        UO.Wait(100)
    NEXT
    RETURN 0
END FUNCTION
```

**參數與執行說明:**

- ChangeAndConfirm 只呼叫命令一次，再以 100 毫秒間隔最多檢查 20 次。1 表示觀察到所需狀態，0 表示拒絕或逾時。這是輔助函式結果，不是新的內建命令。操作呼叫本身也可能耗時。

---

[ru](API-UO-Equip) · [en](API-UO-Equip-en) · [uk](API-UO-Equip-uk) · [de](API-UO-Equip-de) · [fr](API-UO-Equip-fr) · [it](API-UO-Equip-it) · [es](API-UO-Equip-es) · [zh-tw](API-UO-Equip-zh-tw) · [ja](API-UO-Equip-ja) · [ko](API-UO-Equip-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
