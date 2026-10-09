# UO.Disarm

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

卸下雙手部位 1、2 的武器和盾牌，不影響衣服。

## 完整語法

```text
UO.Disarm() -> Integer
```

## 參數

沒有參數。

## 傳回值

Integer Boolean：1 = TRUE 表示本機接受，0 = FALSE 表示拒絕。不是伺服器確認、ID 或數量。伺服器可能稍後拒絕，需在回覆後檢查實際裝備。

這是邏輯結果：1 = TRUE，0 = FALSE。以 VAR result = command(...) 儲存後，可用 IF result = TRUE THEN 或 IF result = 1 THEN；否定結果用 IF result = FALSE THEN 或 IF result = 0 THEN。TRUE/FALSE 不加引號。只呼叫一次並儲存結果；重複呼叫可能再次執行動作或讀取已變更的狀態。

## 行為

- 物品必須已載入，拖曳手必須空閒。卸裝需自己真正的背包，不會改用 GrabBag。不存在、已銷毀或不適合的物品會失敗。UnequipItems 不卸別人的裝備。批次不是原子交易。
- EquipItems/UnequipItems 在接受操作後、下一元素前套用 DressSpeed；Disarm/Undress 在每個已佔用部位後套用。接受的卸裝還遵守 DropDelay。其他 runtime 不變；縮短間隔不會繞過伺服器規則。
- 錯誤參數數量、未知部位名稱或無法轉換的值可能引發腳本錯誤，而非回傳 0。裝備快照只含已載入資料。ChangeAndConfirm 使用 layer=1 表示右手；其他物品請傳入實際部位。
- 陣列回傳 1 表示每項操作都被接受；任何拒絕都回傳 0，但仍處理其餘元素，不會回復。空陣列不動作並回傳 1。Disarm/Undress 在相關部位已空時也回傳 1；部分失敗回傳 0。
- [UO.EquipItems](API-UO-EquipItems-zh-tw) · [UO.UnequipItems](API-UO-UnequipItems-zh-tw) · [UO.DressSpeed](API-UO-DressSpeed-zh-tw) · [UO.DropDelay](API-UO-DropDelay-zh-tw) · [UO.ObjAtLayerEx](API-UO-ObjAtLayerEx-zh-tw)

### 內部函式：從呼叫到結果

Runtime 解析 ID 後呼叫 bridge。物品、部位、擁有者檢查及傳送都在遊戲執行緒完成。EquipItem 讀 ItemData.Layer，GetLayer 仍為目前部位。UnequipExpected 驗證 self 精確 serial 和真正背包。PickUp 失敗不會丟下另一個手持物品。

#### 1. Unequip

卸下雙手部位 1、2 的武器和盾牌，不影響衣服。

Integer Boolean：1 = TRUE 表示本機接受，0 = FALSE 表示拒絕。不是伺服器確認、ID 或數量。伺服器可能稍後拒絕，需在回覆後檢查實際裝備。

專案原始碼: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 函式 `Unequip`.

#### 2. UnequipExpected

Runtime 解析 ID 後呼叫 bridge。物品、部位、擁有者檢查及傳送都在遊戲執行緒完成。EquipItem 讀 ItemData.Layer，GetLayer 仍為目前部位。UnequipExpected 驗證 self 精確 serial 和真正背包。PickUp 失敗不會丟下另一個手持物品。

Integer Boolean：1 = TRUE 表示本機接受，0 = FALSE 表示拒絕。不是伺服器確認、ID 或數量。伺服器可能稍後拒絕，需在回覆後檢查實際裝備。

專案原始碼: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 函式 `UnequipExpected`.

#### 3. PickUp

此呼叫鏈中的 PickUp 接收完整數量，檢查拖曳手、角色狀態及物品，然後傳送拿取請求。一般滑鼠路徑也可能開啟分堆視窗。

C# bool：true 表示本機接受（一般滑鼠路徑也可能開啟分堆視窗），false 表示拒絕；不代表伺服器確認。

專案原始碼: `src/ClassicUO.Client/Game/GameActions.cs`; 函式 `PickUp`.

#### 4. DropItem

DropItem 檢查手中 serial 與目的地，傳送移動請求並設定 ItemHold.Dropped。TryMoveItemRequest 檢查結果，UnequipExpected 據此回傳 1/0。

C# void：沒有回傳值。

專案原始碼: `src/ClassicUO.Client/Game/GameActions.cs`; 函式 `DropItem`.




## 範例

### Disarm — 單一物品或部位

```vb
# Disarm — 單一物品或部位
#
# 卸下雙手部位 1、2 的武器和盾牌，不影響衣服。
#
# Integer Boolean：1 = TRUE 表示本機接受，0 = FALSE 表示拒絕。不是伺服器確認、ID 或數量。伺服器可能稍後拒絕，需在回覆後檢查實際裝備。
#
# 這是邏輯結果：1 = TRUE，0 = FALSE。以 VAR result = command(...) 儲存後，可用 IF result = TRUE THEN 或 IF result
# = 1 THEN；否定結果用 IF result = FALSE THEN 或 IF result = 0 THEN。TRUE/FALSE
# 不加引號。只呼叫一次並儲存結果；重複呼叫可能再次執行動作或讀取已變更的狀態。

SUB Main()
    # 先在遊戲選取合適物品，lasttarget 是其 ID。Equip/WearItem 的部位 1 需右手武器。Unequip(1) 卸右手；Disarm/Undress
    # 使用固定部位。拒絕後不自動重試。

    RETURN UO.Disarm()
END SUB
```

**參數與執行說明:**

- 先在遊戲選取合適物品，lasttarget 是其 ID。Equip/WearItem 的部位 1 需右手武器。Unequip(1) 卸右手；Disarm/Undress 使用固定部位。拒絕後不自動重試。

### Disarm — 兩個物品與保存的 ID

```vb
# Disarm — 兩個物品與保存的 ID
#
# 卸下雙手部位 1、2 的武器和盾牌，不影響衣服。
#
# Integer Boolean：1 = TRUE 表示本機接受，0 = FALSE 表示拒絕。不是伺服器確認、ID 或數量。伺服器可能稍後拒絕，需在回覆後檢查實際裝備。
#
# 這是邏輯結果：1 = TRUE，0 = FALSE。以 VAR result = command(...) 儲存後，可用 IF result = TRUE THEN 或 IF result
# = 1 THEN；否定結果用 IF result = FALSE THEN 或 IF result = 0 THEN。TRUE/FALSE
# 不加引號。只呼叫一次並儲存結果；重複呼叫可能再次執行動作或讀取已變更的狀態。

SUB Main()
    # 0x0F5E 是範例劍，0x1B76 是範例盾。FindType 搜尋已載入的背包物品，ASC 轉換十六進位 ID。卸裝則讀取自己的目前部位。缺少必要物品就結束；陣列放兩個
    # ID，每個物品完整移動。

    VAR first = UO.ObjAtLayerEx(1, UO.Self())
    VAR second = UO.ObjAtLayerEx(2, UO.Self())
    IF first = 0 OrElse second = 0 THEN
        RETURN 0
    END IF
    UO.AddObject("saved_first", first)
    UO.AddObject("saved_second", second)
    RETURN UO.Disarm()
END SUB
```

**參數與執行說明:**

- 0x0F5E 是範例劍，0x1B76 是範例盾。FindType 搜尋已載入的背包物品，ASC 轉換十六進位 ID。卸裝則讀取自己的目前部位。缺少必要物品就結束；陣列放兩個 ID，每個物品完整移動。

### Disarm — 有限等待的完整輔助函式

```vb
# Disarm — 有限等待的完整輔助函式
#
# 卸下雙手部位 1、2 的武器和盾牌，不影響衣服。
#
# Integer Boolean：1 = TRUE 表示本機接受，0 = FALSE 表示拒絕。不是伺服器確認、ID 或數量。伺服器可能稍後拒絕，需在回覆後檢查實際裝備。
#
# 這是邏輯結果：1 = TRUE，0 = FALSE。以 VAR result = command(...) 儲存後，可用 IF result = TRUE THEN 或 IF result
# = 1 THEN；否定結果用 IF result = FALSE THEN 或 IF result = 0 THEN。TRUE/FALSE
# 不加引號。只呼叫一次並儲存結果；重複呼叫可能再次執行動作或讀取已變更的狀態。

SUB Main()
    # ChangeAndConfirm 只呼叫命令一次，再以 100 毫秒間隔最多檢查 20 次。1 表示觀察到所需狀態，0
    # 表示拒絕或逾時。這是輔助函式結果，不是新的內建命令。操作呼叫本身也可能耗時。

    RETURN ChangeAndConfirm()
END SUB

FUNCTION ChangeAndConfirm()
    IF NOT UO.Disarm() THEN
        RETURN 0
    END IF
    DIM layers[1]
    layers[0] = 1
    layers[1] = 2
    FOR attempt = 1 TO 20
        VAR empty = TRUE
        FOR i = 0 TO GetArrayLength(layers) - 1
            IF UO.ObjAtLayerEx(layers[i], UO.Self()) <> 0 THEN
                empty = FALSE
            END IF
        NEXT
        IF empty THEN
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

[ru](API-UO-Disarm) · [en](API-UO-Disarm-en) · [uk](API-UO-Disarm-uk) · [de](API-UO-Disarm-de) · [fr](API-UO-Disarm-fr) · [it](API-UO-Disarm-it) · [es](API-UO-Disarm-es) · [zh-tw](API-UO-Disarm-zh-tw) · [ja](API-UO-Disarm-ja) · [ko](API-UO-Disarm-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
