# UO.SetDress

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

記錄目前穿戴的衣服與護甲。

## 完整語法

```text
UO.SetDress() -> Unit
UO.SetDress(name:String) -> Unit
```

## 參數

- `name` — String 名稱，例如 "travel" 或 "battle"，不區分大小寫。衣物與武器分開儲存，可使用同名。不是 ID 或檔名。只有 SetDress 可省略名稱，儲存供 DressSavedSet/EquipDressSet 使用的獨立預設組。

## 傳回值

Unit：無回傳值。獨立呼叫，不賦值或與 TRUE 比較。儲存/刪除改變記錄，而非裝備。

## 行為

- 衣物部位：3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24；武器：1、2。不含頭髮、鬍鬚、背包、坐騎與銀行。
- 記錄已載入且由自己穿戴的 serial。同名覆寫。儲存為空的部位會在還原時卸入真實背包；全空的組因此會卸下對應裝備。
- 組屬於 runtime 狀態。不建立檔案，也不保證轉移至其他設定檔或新 runtime。整體客戶端狀態的持久化是另一機制。
- [UO.SetDress](API-UO-SetDress-zh-tw) · [UO.Dress](API-UO-Dress-zh-tw) · [UO.DressSavedSet](API-UO-DressSavedSet-zh-tw) · [UO.SetArm](API-UO-SetArm-zh-tw) · [UO.Arm](API-UO-Arm-zh-tw) · [UO.DressSpeed](API-UO-DressSpeed-zh-tw)
- 一般客戶端 host 的這些狀態資料來自 manager.GetPersistentState，同一世界/設定檔的腳本、聊天與巨集共用，並非單一腳本私有。另一行程或明確獨立的 InjectionRuntimeState 使用其他狀態。載入或清理設定檔可能替換它；儲存的 serial 仍須驗證目前世界是否已載入該物件。

### 內部函式：從呼叫到結果

SetEquip 讀取 GetEquips 並儲存快照。Equip 比較部位，透過 EquipSavedItem 或指定 serial 的 UnequipItem 取得結果，再合併拒絕。傳送不等於伺服器確認。

#### 1. SetEquip

記錄目前穿戴的衣服與護甲。

C# void

專案原始碼: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 函式 `SetEquip`.




## 範例

### 直接使用

```vb
# 直接使用
#
# 記錄目前穿戴的衣服與護甲。
#
# Unit：無回傳值。獨立呼叫，不賦值或與 TRUE 比較。儲存/刪除改變記錄，而非裝備。

SUB Main()
    # 先穿戴所需物品；此呼叫不從背包装備。

    UO.SetDress("travel")
END SUB
```

**參數與執行說明:**

- 先穿戴所需物品；此呼叫不從背包装備。

### 名稱與請求模式

```vb
# 名稱與請求模式
#
# 記錄目前穿戴的衣服與護甲。
#
# Unit：無回傳值。獨立呼叫，不賦值或與 TRUE 比較。儲存/刪除改變記錄，而非裝備。

SUB Main()
    # 相同名稱用於不同儲存區。SetDress() 另存預設組，不是選取具名組。

    UO.SetArm("battle")
    UO.SetDress("battle")
    UO.SetDress()
END SUB
```

**參數與執行說明:**

- 相同名稱用於不同儲存區。SetDress() 另存預設組，不是選取具名組。

### 完整輔助情境

```vb
# 完整輔助情境
#
# 記錄目前穿戴的衣服與護甲。
#
# Unit：無回傳值。獨立呼叫，不賦值或與 TRUE 比較。儲存/刪除改變記錄，而非裝備。

SUB Main()
    # SaveIfReady 檢查部位 3（鞋）或 1（右手）；空部位不覆寫。1/0 是輔助函式的結果。

    RETURN SaveIfReady("travel")
END SUB

FUNCTION SaveIfReady(name)
    IF UO.ObjAtLayerEx(3, UO.Self()) = 0 THEN
        RETURN 0
    END IF
    UO.SetDress(name)
    RETURN 1
END FUNCTION
```

**參數與執行說明:**

- SaveIfReady 檢查部位 3（鞋）或 1（右手）；空部位不覆寫。1/0 是輔助函式的結果。

---

[ru](API-UO-SetDress) · [en](API-UO-SetDress-en) · [uk](API-UO-SetDress-uk) · [de](API-UO-SetDress-de) · [fr](API-UO-SetDress-fr) · [it](API-UO-SetDress-it) · [es](API-UO-SetDress-es) · [zh-tw](API-UO-SetDress-zh-tw) · [ja](API-UO-SetDress-ja) · [ko](API-UO-SetDress-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
