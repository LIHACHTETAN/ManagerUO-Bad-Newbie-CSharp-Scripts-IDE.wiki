# UO.DressSavedSet

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

還原以 UO.SetDress() 不帶名稱儲存的衣物組。

## 完整語法

```text
UO.DressSavedSet() -> Any
```

## 參數

沒有參數。

## 傳回值

實際為 Integer Boolean：1 = TRUE，所有必要請求本機接受或部位已相符；0 = FALSE，缺少組、未連線或有拒絕。Any 註冊容許此 Integer。不是 ID、數量或伺服器確認。

這是邏輯結果：1 = TRUE，0 = FALSE。以 VAR result = command(...) 儲存後，可用 IF result = TRUE THEN 或 IF result = 1 THEN；否定結果用 IF result = FALSE THEN 或 IF result = 0 THEN。TRUE/FALSE 不加引號。只呼叫一次並儲存結果；重複呼叫可能再次執行動作或讀取已變更的狀態。

## 行為

- 衣物部位：3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24；武器：1、2。不含頭髮、鬍鬚、背包、坐騎與銀行。
- 記錄已載入且由自己穿戴的 serial。同名覆寫。儲存為空的部位會在還原時卸入真實背包；全空的組因此會卸下對應裝備。
- 組屬於 runtime 狀態。不建立檔案，也不保證轉移至其他設定檔或新 runtime。整體客戶端狀態的持久化是另一機制。
- 已相符的 ID 跳過，不再 use/pickup。不以相似 type 替代消失物品。失敗不回復先前動作，也不阻止其他嘗試。需要連線、已載入物品及卸裝用的真實背包。
- UO.Set("equipfordress", 0)：使用物品，初始模式；非零：pickup/equip。兩者檢查可穿戴部位，不重複切換已穿戴物品。接受後套用 DressSpeed，卸裝另套用 DropDelay。
- Dress/Arm 即使被拒絕仍回傳 Unit。接受訊息不是伺服器確認；後續依賴裝備時請有限等待並檢查部位。
- [UO.SetDress](API-UO-SetDress-zh-tw) · [UO.Dress](API-UO-Dress-zh-tw) · [UO.DressSavedSet](API-UO-DressSavedSet-zh-tw) · [UO.SetArm](API-UO-SetArm-zh-tw) · [UO.Arm](API-UO-Arm-zh-tw) · [UO.DressSpeed](API-UO-DressSpeed-zh-tw)

### 內部函式：從呼叫到結果

SetEquip 讀取 GetEquips 並儲存快照。Equip 比較部位，透過 EquipSavedItem 或指定 serial 的 UnequipItem 取得結果，再合併拒絕。傳送不等於伺服器確認。

#### 1. Equip

還原以 UO.SetDress() 不帶名稱儲存的衣物組。

實際為 Integer Boolean：1 = TRUE，所有必要請求本機接受或部位已相符；0 = FALSE，缺少組、未連線或有拒絕。Any 註冊容許此 Integer。不是 ID、數量或伺服器確認。

專案原始碼: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 函式 `Equip`.

#### 2. EquipSavedItem

UO.Set("equipfordress", 0)：使用物品，初始模式；非零：pickup/equip。兩者檢查可穿戴部位，不重複切換已穿戴物品。接受後套用 DressSpeed，卸裝另套用 DropDelay。

Integer Boolean：1 = TRUE 表示本機接受，0 = FALSE 表示拒絕。不是伺服器確認、ID 或數量。伺服器可能稍後拒絕，需在回覆後檢查實際裝備。

專案原始碼: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 函式 `EquipSavedItem`.

#### 3. UnequipItem

已相符的 ID 跳過，不再 use/pickup。不以相似 type 替代消失物品。失敗不回復先前動作，也不阻止其他嘗試。需要連線、已載入物品及卸裝用的真實背包。

Integer Boolean：1 = TRUE 表示本機接受，0 = FALSE 表示拒絕。不是伺服器確認、ID 或數量。伺服器可能稍後拒絕，需在回覆後檢查實際裝備。

專案原始碼: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 函式 `UnequipItem`.




## 範例

### 直接使用

```vb
# 直接使用
#
# 還原以 UO.SetDress() 不帶名稱儲存的衣物組。
#
# 實際為 Integer Boolean：1 = TRUE，所有必要請求本機接受或部位已相符；0 = FALSE，缺少組、未連線或有拒絕。Any 註冊容許此 Integer。不是
# ID、數量或伺服器確認。
#
# 這是邏輯結果：1 = TRUE，0 = FALSE。以 VAR result = command(...) 儲存後，可用 IF result = TRUE THEN 或 IF result
# = 1 THEN；否定結果用 IF result = FALSE THEN 或 IF result = 0 THEN。TRUE/FALSE
# 不加引號。只呼叫一次並儲存結果；重複呼叫可能再次執行動作或讀取已變更的狀態。

SUB Main()
    # 先在同一 runtime 儲存組。每次還原前立即儲存會將目標覆寫成當前装備。

    RETURN UO.DressSavedSet()
END SUB
```

**參數與執行說明:**

- 先在同一 runtime 儲存組。每次還原前立即儲存會將目標覆寫成當前装備。

### 名稱與請求模式

```vb
# 名稱與請求模式
#
# 還原以 UO.SetDress() 不帶名稱儲存的衣物組。
#
# 實際為 Integer Boolean：1 = TRUE，所有必要請求本機接受或部位已相符；0 = FALSE，缺少組、未連線或有拒絕。Any 註冊容許此 Integer。不是
# ID、數量或伺服器確認。
#
# 這是邏輯結果：1 = TRUE，0 = FALSE。以 VAR result = command(...) 儲存後，可用 IF result = TRUE THEN 或 IF result
# = 1 THEN；否定結果用 IF result = FALSE THEN 或 IF result = 0 THEN。TRUE/FALSE
# 不加引號。只呼叫一次並儲存結果；重複呼叫可能再次執行動作或讀取已變更的狀態。

SUB Main()
    # equipfordress 非零：pickup/equip；350 是 DressSpeed 毫秒。設定保留，是否成功由伺服器決定。

    UO.Set("equipfordress", 1)
    UO.DressSpeed(350)
    RETURN UO.DressSavedSet()
END SUB
```

**參數與執行說明:**

- equipfordress 非零：pickup/equip；350 是 DressSpeed 毫秒。設定保留，是否成功由伺服器決定。

### 完整輔助情境

```vb
# 完整輔助情境
#
# 還原以 UO.SetDress() 不帶名稱儲存的衣物組。
#
# 實際為 Integer Boolean：1 = TRUE，所有必要請求本機接受或部位已相符；0 = FALSE，缺少組、未連線或有拒絕。Any 註冊容許此 Integer。不是
# ID、數量或伺服器確認。
#
# 這是邏輯結果：1 = TRUE，0 = FALSE。以 VAR result = command(...) 儲存後，可用 IF result = TRUE THEN 或 IF result
# = 1 THEN；否定結果用 IF result = FALSE THEN 或 IF result = 0 THEN。TRUE/FALSE
# 不加引號。只呼叫一次並儲存結果；重複呼叫可能再次執行動作或讀取已變更的狀態。

SUB Main()
    # lasttarget 必須屬於已儲存組。3 是鞋，1 是右手。AwaitSlot 最多檢查 20 次，每次間隔 100 毫秒，不重送命令；只確認此物品。

    VAR expected = ASC(UO.GetSerial("lasttarget"), 0)
    IF expected = 0 THEN
        RETURN 0
    END IF
    IF NOT UO.DressSavedSet() THEN
        RETURN 0
    END IF
    RETURN AwaitSlot(3, expected)
END SUB

FUNCTION AwaitSlot(layer, expected)
    FOR attempt = 1 TO 20
        IF UO.ObjAtLayerEx(layer, UO.Self()) = expected THEN
            RETURN 1
        END IF
        UO.Wait(100)
    NEXT
    RETURN 0
END FUNCTION
```

**參數與執行說明:**

- lasttarget 必須屬於已儲存組。3 是鞋，1 是右手。AwaitSlot 最多檢查 20 次，每次間隔 100 毫秒，不重送命令；只確認此物品。

---

[ru](API-UO-DressSavedSet) · [en](API-UO-DressSavedSet-en) · [uk](API-UO-DressSavedSet-uk) · [de](API-UO-DressSavedSet-de) · [fr](API-UO-DressSavedSet-fr) · [it](API-UO-DressSavedSet-it) · [es](API-UO-DressSavedSet-es) · [zh-tw](API-UO-DressSavedSet-zh-tw) · [ja](API-UO-DressSavedSet-ja) · [ko](API-UO-DressSavedSet-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
