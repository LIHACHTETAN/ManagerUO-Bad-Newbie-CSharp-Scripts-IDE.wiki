# UO.RemoveEarrings

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

請求從圖層 Ear 中刪除項目。

## 完整語法

```text
UO.RemoveEarrings() -> Unit
```

## 參數

沒有參數。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- ExecuteLegacyManualAlias 呼叫 Unequip("Ear")。 ConvertLayer選擇數位層，bridge.Unequip要求轉移到背包。
- legacy指令內部Unequip（1/0）的結果被丟棄；撥打單獨的線路。如果沒有物品/背包，請求可能不會被執行。呼叫後的ObjAtLayer檢查僅讀取本地狀態。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteLegacyManualAlias

請求從圖層 Ear 中刪除項目。

ExecuteLegacyManualAlias 呼叫 Unequip("Ear")。 ConvertLayer選擇數位層，bridge.Unequip要求轉移到背包。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteLegacyManualAlias`.

#### 2. Unequip

ExecuteLegacyManualAlias 呼叫 Unequip("Ear")。 ConvertLayer選擇數位層，bridge.Unequip要求轉移到背包。

legacy指令內部Unequip（1/0）的結果被丟棄；撥打單獨的線路。如果沒有物品/背包，請求可能不會被執行。呼叫後的ObjAtLayer檢查僅讀取本地狀態。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `Unequip`.

#### 3. Unequip

legacy指令內部Unequip（1/0）的結果被丟棄；撥打單獨的線路。如果沒有物品/背包，請求可能不會被執行。呼叫後的ObjAtLayer檢查僅讀取本地狀態。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `Unequip`.

legacy指令內部Unequip（1/0）的結果被丟棄；撥打單獨的線路。如果沒有物品/背包，請求可能不會被執行。呼叫後的ObjAtLayer檢查僅讀取本地狀態。


## 範例

### 直接來電

```vb
# 直接來電
#
# 請求從圖層 Ear 中刪除項目。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 請求從圖層 Ear 中刪除項目。

    # 請求從圖層 Ear 中刪除項目。
    UO.RemoveEarrings()
End Sub
```

**參數與執行說明:**

- 請求從圖層 Ear 中刪除項目。

### 顯式選項

```vb
# 顯式選項
#
# 請求從圖層 Ear 中刪除項目。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # ExecuteLegacyManualAlias 呼叫 Unequip("Ear")。 ConvertLayer 選擇數層，
    # bridge.Unequip 請求轉移到背包。

    # ExecuteLegacyManualAlias 呼叫 Unequip("Ear")。 ConvertLayer選擇數位層，bridge.Unequip要求轉移到背包。
    UO.Print(UO.ObjAtLayer("Ear"))
    UO.RemoveEarrings()
End Sub
```

**參數與執行說明:**

- ExecuteLegacyManualAlias 呼叫 Unequip("Ear")。 ConvertLayer選擇數位層，bridge.Unequip要求轉移到背包。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 請求從圖層 Ear 中刪除項目。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # legacy指令內部Unequip（1/0）的結果被丟棄；分別打電話
    # 線。如果沒有物品/背包，請求可能不會被執行。檢查ObjAtLayer後
    # 此呼叫僅讀取本地狀態。

    # legacy指令內部Unequip（1/0）的結果被丟棄；撥打單獨的線路。如果沒有物品/背包，請求可能不會被執行。呼叫後的ObjAtLayer檢查僅讀取本地狀態。
    UO.RemoveEarrings()
    UO.Wait(500)
    UO.Print(UO.ObjAtLayer("Ear"))
End Sub
```

**參數與執行說明:**

- legacy指令內部Unequip（1/0）的結果被丟棄；撥打單獨的線路。如果沒有物品/背包，請求可能不會被執行。呼叫後的ObjAtLayer檢查僅讀取本地狀態。

---

[ru](API-UO-RemoveEarrings) · [en](API-UO-RemoveEarrings-en) · [uk](API-UO-RemoveEarrings-uk) · [de](API-UO-RemoveEarrings-de) · [fr](API-UO-RemoveEarrings-fr) · [it](API-UO-RemoveEarrings-it) · [es](API-UO-RemoveEarrings-es) · [zh-tw](API-UO-RemoveEarrings-zh-tw) · [ja](API-UO-RemoveEarrings-ja) · [ko](API-UO-RemoveEarrings-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
