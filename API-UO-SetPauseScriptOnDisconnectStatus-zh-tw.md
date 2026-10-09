# UO.SetPauseScriptOnDisconnectStatus

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

更改腳本在連線遺失時暫停的規則。

## 完整語法

```text
UO.SetPauseScriptOnDisconnectStatus(Value:Any) -> Unit
```

## 參數

- `Value` — 0 關閉；任何非零整數包括。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- SetPauseScriptOnDisconnectStatus 設定 _manager.PauseScriptsOnDisconnect = enabled != 0。已經執行的腳本不會在此處收到 PauseResumeScript 命令。
- 更改客戶端設定。該值不是連接測試的結果，並且不確認伺服器的處理。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

更改腳本在連線遺失時暫停的規則。

SetPauseScriptOnDisconnectStatus 設定 _manager.PauseScriptsOnDisconnect = enabled != 0。已經執行的腳本不會在此處收到 PauseResumeScript 命令。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. SetPauseScriptOnDisconnectStatus

SetPauseScriptOnDisconnectStatus 設定 _manager.PauseScriptsOnDisconnect = enabled != 0。已經執行的腳本不會在此處收到 PauseResumeScript 命令。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `SetPauseScriptOnDisconnectStatus`.

更改客戶端設定。該值不是連接測試的結果，並且不確認伺服器的處理。


## 範例

### 直接來電

```vb
# 直接來電
#
# 更改腳本在連線遺失時暫停的規則。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 更改腳本在連線遺失時暫停的規則。

    # 更改腳本在連線遺失時暫停的規則。
    UO.SetPauseScriptOnDisconnectStatus(1)
End Sub
```

**參數與執行說明:**

- 更改腳本在連線遺失時暫停的規則。

### 顯式選項

```vb
# 顯式選項
#
# 更改腳本在連線遺失時暫停的規則。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # SetPauseScriptOnDisconnectStatus 設定 _manager.PauseScriptsOnDisconnect = enabled != 0。已經
    # 此處執行的腳本不會收到 PauseResumeScript 命令。

    # SetPauseScriptOnDisconnectStatus 設定 _manager.PauseScriptsOnDisconnect = enabled != 0。已經執行的腳本不會在此處收到 PauseResumeScript 命令。
    UO.SetPauseScriptOnDisconnectStatus(0)
End Sub
```

**參數與執行說明:**

- SetPauseScriptOnDisconnectStatus 設定 _manager.PauseScriptsOnDisconnect = enabled != 0。已經執行的腳本不會在此處收到 PauseResumeScript 命令。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 更改腳本在連線遺失時暫停的規則。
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
    UO.SetPauseScriptOnDisconnectStatus(mode)
End Sub
```

**參數與執行說明:**

- 更改客戶端設定。該值不是連接測試的結果，並且不確認伺服器的處理。

---

[ru](API-UO-SetPauseScriptOnDisconnectStatus) · [en](API-UO-SetPauseScriptOnDisconnectStatus-en) · [uk](API-UO-SetPauseScriptOnDisconnectStatus-uk) · [de](API-UO-SetPauseScriptOnDisconnectStatus-de) · [fr](API-UO-SetPauseScriptOnDisconnectStatus-fr) · [it](API-UO-SetPauseScriptOnDisconnectStatus-it) · [es](API-UO-SetPauseScriptOnDisconnectStatus-es) · [zh-tw](API-UO-SetPauseScriptOnDisconnectStatus-zh-tw) · [ja](API-UO-SetPauseScriptOnDisconnectStatus-ja) · [ko](API-UO-SetPauseScriptOnDisconnectStatus-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
