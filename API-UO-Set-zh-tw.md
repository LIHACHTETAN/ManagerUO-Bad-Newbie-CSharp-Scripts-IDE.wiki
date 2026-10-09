# UO.Set

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

更改三個 legacy 設定之一。

## 完整語法

```text
UO.Set(name:String, value:Integer) -> Unit
UO.Set(name:String, valueStr:String) -> Unit
```

## 參數

- `name` — 不區分大小寫的字串："finddistance"、"grabdelay" 或 "equipfordress"。未知的名字被默默無視。
- `value` — Integer 或 decimal/0x-文字。對於字串形式 TryStr2Int；無效文字變成 0，而不是錯誤。
- `valueStr` — Integer 或 decimal/0x-文字。對於字串形式 TryStr2Int；無效文字變成 0，而不是錯誤。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- finddistance 呼叫 bridge.SetFindDistance，grabdelay 呼叫 bridge.SetGrabDelay，equipfordress 分配 state.UseEquipForDress。這是三個獨立的設定；不存在通用的 setter 任意屬性。
- 字串值首先從 TryStr2Int 轉換為 fallback=0。因此，拼字錯誤可能會將 0 寫入已識別的設定中。 Set本人不找東西，也不換衣服。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. Set

更改三個 legacy 設定之一。

finddistance 呼叫 bridge.SetFindDistance，grabdelay 呼叫 bridge.SetGrabDelay，equipfordress 分配 state.UseEquipForDress。這是三個獨立的設定；不存在通用的 setter 任意屬性。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `Set`.

#### 2. SetFindDistance

finddistance 呼叫 bridge.SetFindDistance，grabdelay 呼叫 bridge.SetGrabDelay，equipfordress 分配 state.UseEquipForDress。這是三個獨立的設定；不存在通用的 setter 任意屬性。

字串值首先從 TryStr2Int 轉換為 fallback=0。因此，拼字錯誤可能會將 0 寫入已識別的設定中。 Set本人不找東西，也不換衣服。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `SetFindDistance`.

#### 3. SetGrabDelay

字串值首先從 TryStr2Int 轉換為 fallback=0。因此，拼字錯誤可能會將 0 寫入已識別的設定中。 Set本人不找東西，也不換衣服。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `SetGrabDelay`.

字串值首先從 TryStr2Int 轉換為 fallback=0。因此，拼字錯誤可能會將 0 寫入已識別的設定中。 Set本人不找東西，也不換衣服。


## 範例

### 直接來電

```vb
# 直接來電
#
# 更改三個 legacy 設定之一。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 更改三個 legacy 設定之一。

    # 更改三個 legacy 設定之一。
    UO.Set("finddistance", 10)
End Sub
```

**參數與執行說明:**

- 更改三個 legacy 設定之一。

### 顯式選項

```vb
# 顯式選項
#
# 更改三個 legacy 設定之一。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # finddistance 呼叫 bridge.SetFindDistance、grabdelay - bridge.SetGrabDelay、equipfordress
    # 分配 state.UseEquipForDress。這是三個獨立的設定；通用setter
    # 不存在任意屬性。

    # finddistance 呼叫 bridge.SetFindDistance，grabdelay 呼叫 bridge.SetGrabDelay，equipfordress 分配 state.UseEquipForDress。這是三個獨立的設定；不存在通用的 setter 任意屬性。
    UO.Set("grabdelay", "250")
End Sub
```

**參數與執行說明:**

- finddistance 呼叫 bridge.SetFindDistance，grabdelay 呼叫 bridge.SetGrabDelay，equipfordress 分配 state.UseEquipForDress。這是三個獨立的設定；不存在通用的 setter 任意屬性。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 更改三個 legacy 設定之一。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 字串值首先從 TryStr2Int 轉換為 fallback=0。因此可能會出現拼字錯誤
    # 將 0 寫入已識別的設定。 Set本人不找物品，也不換衣服。

    # 字串值首先從 TryStr2Int 轉換為 fallback=0。因此，拼字錯誤可能會將 0 寫入已識別的設定中。 Set本人不找東西，也不換衣服。
    UO.Set("equipfordress", 1)
    UO.Print(UO.FindDistance())
End Sub
```

**參數與執行說明:**

- 字串值首先從 TryStr2Int 轉換為 fallback=0。因此，拼字錯誤可能會將 0 寫入已識別的設定中。 Set本人不找東西，也不換衣服。

---

[ru](API-UO-Set) · [en](API-UO-Set-en) · [uk](API-UO-Set-uk) · [de](API-UO-Set-de) · [fr](API-UO-Set-fr) · [it](API-UO-Set-it) · [es](API-UO-Set-es) · [zh-tw](API-UO-Set-zh-tw) · [ja](API-UO-Set-ja) · [ko](API-UO-Set-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
