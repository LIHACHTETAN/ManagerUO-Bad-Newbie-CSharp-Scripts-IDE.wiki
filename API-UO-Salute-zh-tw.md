# UO.Salute

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

請求問候動畫。

## 完整語法

```text
UO.Salute() -> Unit
```

## 參數

沒有參數。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- Salute透過Invoke呼叫GameActions.EmoteAction("salute")。這是角色的動作，而不是UO.Say的文字。
- 在範例中，WAIT 僅指定腳本暫停；暫停的結束並不能證明伺服器已經完成了請求。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

請求問候動畫。

Salute透過Invoke呼叫GameActions.EmoteAction("salute")。這是角色的動作，而不是UO.Say的文字。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. Salute

Salute透過Invoke呼叫GameActions.EmoteAction("salute")。這是角色的動作，而不是UO.Say的文字。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `Salute`.

在範例中，WAIT 僅指定腳本暫停；暫停的結束並不能證明伺服器已經完成了請求。


## 範例

### 直接來電

```vb
# 直接來電
#
# 請求問候動畫。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 請求問候動畫。

    # 請求問候動畫。
    UO.Salute()
End Sub
```

**參數與執行說明:**

- 請求問候動畫。

### 顯式選項

```vb
# 顯式選項
#
# 請求問候動畫。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # Salute透過Invoke呼叫GameActions.EmoteAction("salute")。這是角色動作，不是
    # 文字 UO.Say。

    # Salute透過Invoke呼叫GameActions.EmoteAction("salute")。這是角色的動作，而不是UO.Say的文字。
    If UO.IsOnline() Then
        UO.Salute()
    End If
End Sub
```

**參數與執行說明:**

- Salute透過Invoke呼叫GameActions.EmoteAction("salute")。這是角色的動作，而不是UO.Say的文字。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 請求問候動畫。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 在範例中，WAIT 僅指定腳本暫停；暫停結束並不證明請求已完成
    # 伺服器。

    # 在範例中，WAIT 僅指定腳本暫停；暫停的結束並不能證明伺服器已經完成了請求。
    UO.Salute()
    UO.Wait(1000)
    UO.Print("Salute requested")
End Sub
```

**參數與執行說明:**

- 在範例中，WAIT 僅指定腳本暫停；暫停的結束並不能證明伺服器已經完成了請求。

---

[ru](API-UO-Salute) · [en](API-UO-Salute-en) · [uk](API-UO-Salute-uk) · [de](API-UO-Salute-de) · [fr](API-UO-Salute-fr) · [it](API-UO-Salute-it) · [es](API-UO-Salute-es) · [zh-tw](API-UO-Salute-zh-tw) · [ja](API-UO-Salute-ja) · [ko](API-UO-Salute-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
