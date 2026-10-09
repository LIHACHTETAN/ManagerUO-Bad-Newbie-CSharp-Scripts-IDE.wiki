# UO.HelpRequest

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

請求伺服器幫助選單。

## 完整語法

```text
UO.HelpRequest() -> Unit
```

## 參數

沒有參數。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- ExecuteClientApiCompatibility 原因 HelpRequest，其中透過 Invoke 傳達 GameActions.RequestHelp。菜單的內容由伺服器決定。
- 在範例中，WAIT 僅指定腳本暫停；暫停的結束並不能證明伺服器已經完成了請求。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

請求伺服器幫助選單。

ExecuteClientApiCompatibility 原因 HelpRequest，其中透過 Invoke 傳達 GameActions.RequestHelp。菜單的內容由伺服器決定。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. HelpRequest

ExecuteClientApiCompatibility 原因 HelpRequest，其中透過 Invoke 傳達 GameActions.RequestHelp。菜單的內容由伺服器決定。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `HelpRequest`.

在範例中，WAIT 僅指定腳本暫停；暫停的結束並不能證明伺服器已經完成了請求。


## 範例

### 直接來電

```vb
# 直接來電
#
# 請求伺服器幫助選單。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 請求伺服器幫助選單。

    # 請求伺服器幫助選單。
    UO.HelpRequest()
End Sub
```

**參數與執行說明:**

- 請求伺服器幫助選單。

### 顯式選項

```vb
# 顯式選項
#
# 請求伺服器幫助選單。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # ExecuteClientApiCompatibility 原因 HelpRequest，其中透過 Invoke 傳達
    # GameActions.RequestHelp。菜單的內容由伺服器決定。

    # ExecuteClientApiCompatibility 原因 HelpRequest，其中透過 Invoke 傳達 GameActions.RequestHelp。菜單的內容由伺服器決定。
    If UO.IsOnline() Then
        UO.HelpRequest()
    End If
End Sub
```

**參數與執行說明:**

- ExecuteClientApiCompatibility 原因 HelpRequest，其中透過 Invoke 傳達 GameActions.RequestHelp。菜單的內容由伺服器決定。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 請求伺服器幫助選單。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 在範例中，WAIT 僅指定腳本暫停；暫停結束並不證明請求已完成
    # 伺服器。

    # 在範例中，WAIT 僅指定腳本暫停；暫停的結束並不能證明伺服器已經完成了請求。
    If UO.IsOnline() Then
        UO.HelpRequest()
        UO.Print("Help requested")
    End If
End Sub
```

**參數與執行說明:**

- 在範例中，WAIT 僅指定腳本暫停；暫停的結束並不能證明伺服器已經完成了請求。

---

[ru](API-UO-HelpRequest) · [en](API-UO-HelpRequest-en) · [uk](API-UO-HelpRequest-uk) · [de](API-UO-HelpRequest-de) · [fr](API-UO-HelpRequest-fr) · [it](API-UO-HelpRequest-it) · [es](API-UO-HelpRequest-es) · [zh-tw](API-UO-HelpRequest-zh-tw) · [ja](API-UO-HelpRequest-ja) · [ko](API-UO-HelpRequest-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
