# UO.SetEasyUO

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

將字串值寫入 Windows registry EasyUO。

## 完整語法

```text
UO.SetEasyUO(number:Any, value:Any) -> Unit
```

## 參數

- `number` — Integer 值編號，格式為 decimal，不含 * 字首。
- `value` — 透過 ToString 發送簡訊；儲存為已發送。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- 在 Windows 上開啟/建立具有寫入權限的 HKCU\Software\EasyUO，SetValue(decimalNumber,value,RegistryValueKind.String)。在其他作業系統上，它會顯示一則訊息但不會記錄它。
- 這是目前用戶 registry 的外部永久條目，而不是 scoped global runtime 也不是遊戲 serial。此功能不會隱藏對 registry 的存取錯誤。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. SetEasyUO

將字串值寫入 Windows registry EasyUO。

在 Windows 上開啟/建立具有寫入權限的 HKCU\Software\EasyUO，SetValue(decimalNumber,value,RegistryValueKind.String)。在其他作業系統上，它會顯示一則訊息但不會記錄它。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `SetEasyUO`.

#### 2. SetEasyUO

在 Windows 上開啟/建立具有寫入權限的 HKCU\Software\EasyUO，SetValue(decimalNumber,value,RegistryValueKind.String)。在其他作業系統上，它會顯示一則訊息但不會記錄它。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `SetEasyUO`.

這是目前用戶 registry 的外部永久條目，而不是 scoped global runtime 也不是遊戲 serial。此功能不會隱藏對 registry 的存取錯誤。


## 範例

### 直接來電

```vb
# 直接來電
#
# 將字串值寫入 Windows registry EasyUO。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 將字串值寫入 Windows registry EasyUO。

    # 將字串值寫入 Windows registry EasyUO。
    UO.SetEasyUO(9001, "manual-example")
End Sub
```

**參數與執行說明:**

- 將字串值寫入 Windows registry EasyUO。

### 顯式選項

```vb
# 顯式選項
#
# 將字串值寫入 Windows registry EasyUO。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 在 Windows 上開啟/建立具有寫入權限的 HKCU\Software\EasyUO，
    # SetValue（decimalNumber、value、RegistryValueKind.String）。在其他作業系統上，它會顯示一則訊息，但不會
    # 寫下。

    # 在 Windows 上開啟/建立具有寫入權限的 HKCU\Software\EasyUO，SetValue(decimalNumber,value,RegistryValueKind.String)。在其他作業系統上，它會顯示一則訊息但不會記錄它。
    UO.SetEasyUO(9001, "")
End Sub
```

**參數與執行說明:**

- 在 Windows 上開啟/建立具有寫入權限的 HKCU\Software\EasyUO，SetValue(decimalNumber,value,RegistryValueKind.String)。在其他作業系統上，它會顯示一則訊息但不會記錄它。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 將字串值寫入 Windows registry EasyUO。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 這是目前使用者 registry 中的外部永久條目，不是 scoped global runtime 也不是
    # 遊戲serial。此功能不會隱藏對 registry 的存取錯誤。

    # 這是目前用戶 registry 的外部永久條目，而不是 scoped global runtime 也不是遊戲 serial。此功能不會隱藏對 registry 的存取錯誤。
    UO.SetEasyUO(9001, "manual-example")
    UO.Print(UO.GetEasyUO(9001))
End Sub
```

**參數與執行說明:**

- 這是目前用戶 registry 的外部永久條目，而不是 scoped global runtime 也不是遊戲 serial。此功能不會隱藏對 registry 的存取錯誤。

---

[ru](API-UO-SetEasyUO) · [en](API-UO-SetEasyUO-en) · [uk](API-UO-SetEasyUO-uk) · [de](API-UO-SetEasyUO-de) · [fr](API-UO-SetEasyUO-fr) · [it](API-UO-SetEasyUO-it) · [es](API-UO-SetEasyUO-es) · [zh-tw](API-UO-SetEasyUO-zh-tw) · [ja](API-UO-SetEasyUO-ja) · [ko](API-UO-SetEasyUO-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
