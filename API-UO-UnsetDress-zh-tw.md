# UO.UnsetDress

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

刪除衣物組記錄，不脫下物品。

## 完整語法

```text
UO.UnsetDress(name:String) -> Unit
```

## 參數

- `name` — String 名稱，例如 "travel" 或 "battle"，不區分大小寫。衣物與武器分開儲存，可使用同名。不是 ID 或檔名。只有 SetDress 可省略名稱，儲存供 DressSavedSet/EquipDressSet 使用的獨立預設組。

## 傳回值

Unit：無回傳值。獨立呼叫，不賦值或與 TRUE 比較。儲存/刪除改變記錄，而非裝備。

## 行為

- 衣物部位：3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24；武器：1、2。不含頭髮、鬍鬚、背包、坐騎與銀行。
- 記錄已載入且由自己穿戴的 serial。同名覆寫。儲存為空的部位會在還原時卸入真實背包；全空的組因此會卸下對應裝備。
- 組屬於 runtime 狀態。不建立檔案，也不保證轉移至其他設定檔或新 runtime。整體客戶端狀態的持久化是另一機制。
- 只刪除指定記錄。裝備、其他名稱及另一類組不變。可重複刪除不存在的記錄；兩個 Unset 均需名稱。
- [UO.SetDress](API-UO-SetDress-zh-tw) · [UO.Dress](API-UO-Dress-zh-tw) · [UO.DressSavedSet](API-UO-DressSavedSet-zh-tw) · [UO.SetArm](API-UO-SetArm-zh-tw) · [UO.Arm](API-UO-Arm-zh-tw) · [UO.DressSpeed](API-UO-DressSpeed-zh-tw)
- 一般客戶端 host 的這些狀態資料來自 manager.GetPersistentState，同一世界/設定檔的腳本、聊天與巨集共用，並非單一腳本私有。另一行程或明確獨立的 InjectionRuntimeState 使用其他狀態。載入或清理設定檔可能替換它；儲存的 serial 仍須驗證目前世界是否已載入該物件。

### 內部函式：從呼叫到結果

SetEquip 讀取 GetEquips 並儲存快照。Equip 比較部位，透過 EquipSavedItem 或指定 serial 的 UnequipItem 取得結果，再合併拒絕。傳送不等於伺服器確認。

#### 1. UnsetDress

刪除衣物組記錄，不脫下物品。

C# void

專案原始碼: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 函式 `UnsetDress`.




## 範例

### 直接使用

```vb
# 直接使用
#
# 刪除衣物組記錄，不脫下物品。
#
# Unit：無回傳值。獨立呼叫，不賦值或與 TRUE 比較。儲存/刪除改變記錄，而非裝備。

SUB Main()
    # 只刪記錄，保留裝備。

    UO.UnsetDress("travel")
END SUB
```

**參數與執行說明:**

- 只刪記錄，保留裝備。

### 名稱與請求模式

```vb
# 名稱與請求模式
#
# 刪除衣物組記錄，不脫下物品。
#
# Unit：無回傳值。獨立呼叫，不賦值或與 TRUE 比較。儲存/刪除改變記錄，而非裝備。

SUB Main()
    # 分別刪除 travel、battle；另一類組不變。

    UO.UnsetDress("travel")
    UO.UnsetDress("battle")
END SUB
```

**參數與執行說明:**

- 分別刪除 travel、battle；另一類組不變。

### 完整輔助情境

```vb
# 完整輔助情境
#
# 刪除衣物組記錄，不脫下物品。
#
# Unit：無回傳值。獨立呼叫，不賦值或與 TRUE 比較。儲存/刪除改變記錄，而非裝備。

SUB Main()
    # 完整 CleanupSets 刪除兩個自用名稱；prefix 組合名稱而非路徑。

    CleanupSets("mine_")
END SUB

SUB CleanupSets(prefix)
    UO.UnsetDress(prefix + "travel")
    UO.UnsetDress(prefix + "battle")
END SUB
```

**參數與執行說明:**

- 完整 CleanupSets 刪除兩個自用名稱；prefix 組合名稱而非路徑。

---

[ru](API-UO-UnsetDress) · [en](API-UO-UnsetDress-en) · [uk](API-UO-UnsetDress-uk) · [de](API-UO-UnsetDress-de) · [fr](API-UO-UnsetDress-fr) · [it](API-UO-UnsetDress-it) · [es](API-UO-UnsetDress-es) · [zh-tw](API-UO-UnsetDress-zh-tw) · [ja](API-UO-UnsetDress-ja) · [ko](API-UO-UnsetDress-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
