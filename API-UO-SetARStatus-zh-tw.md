# UO.SetARStatus

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

啟用或停用自動重新連線。

## 完整語法

```text
UO.SetARStatus(Value:Any) -> Unit
```

## 參數

- `Value` — 0 關閉；任何非零整數包括。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- Bridge.SetAutoReconnect 變更自動重連設定。該值解釋為 enabled != 0；無法立即登入/登出伺服器。
- 更改客戶端設定。該值不是連接測試的結果，並且不確認伺服器的處理。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

啟用或停用自動重新連線。

Bridge.SetAutoReconnect 變更自動重連設定。該值解釋為 enabled != 0；無法立即登入/登出伺服器。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. SetAutoReconnect

Bridge.SetAutoReconnect 變更自動重連設定。該值解釋為 enabled != 0；無法立即登入/登出伺服器。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `SetAutoReconnect`.

更改客戶端設定。該值不是連接測試的結果，並且不確認伺服器的處理。


## 範例

### 直接來電

```vb
# 直接來電
#
# 啟用或停用自動重新連線。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 啟用或停用自動重新連線。

    # 啟用或停用自動重新連線。
    UO.SetARStatus(1)
End Sub
```

**參數與執行說明:**

- 啟用或停用自動重新連線。

### 顯式選項

```vb
# 顯式選項
#
# 啟用或停用自動重新連線。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # Bridge.SetAutoReconnect 變更自動重連設定。意義被解讀
    # 為 enabled != 0；無法立即登入/登出伺服器。

    # Bridge.SetAutoReconnect 變更自動重連設定。該值解釋為 enabled != 0；無法立即登入/登出伺服器。
    UO.SetARStatus(0)
End Sub
```

**參數與執行說明:**

- Bridge.SetAutoReconnect 變更自動重連設定。該值解釋為 enabled != 0；無法立即登入/登出伺服器。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 啟用或停用自動重新連線。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 更改客戶端設定。該值不是連接測試的結果，也不是
    # 確認伺服器的處理。

    # 更改客戶端設定。該值不是連接測試的結果，並且不確認伺服器的處理。
    ApplyMode(1)
End Sub

Sub ApplyMode(mode)
    # mode 作為單獨的參數傳遞
    UO.SetARStatus(mode)
End Sub
```

**參數與執行說明:**

- 更改客戶端設定。該值不是連接測試的結果，並且不確認伺服器的處理。

---

[ru](API-UO-SetARStatus) · [en](API-UO-SetARStatus-en) · [uk](API-UO-SetARStatus-uk) · [de](API-UO-SetARStatus-de) · [fr](API-UO-SetARStatus-fr) · [it](API-UO-SetARStatus-it) · [es](API-UO-SetARStatus-es) · [zh-tw](API-UO-SetARStatus-zh-tw) · [ja](API-UO-SetARStatus-ja) · [ko](API-UO-SetARStatus-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
