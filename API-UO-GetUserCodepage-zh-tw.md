# UO.GetUserCodepage

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

返回 Encoding.Default.CodePage 而不讀取設定檔設定。

## 完整語法

```text
UO.GetUserCodepage() -> Integer
```

## 參數

沒有參數。

## 傳回值

Integer - 目前進程的 Encoding.Default.CodePage。這是.NET 編碼，而不是選定的UO 語音編碼。

## 行為

- 返回 Encoding.Default.CodePage 而不讀取設定檔設定。該值取決於環境.NET；不能認為有保證 Windows ANSI。
- 讀取目前本地狀態。無包，target，自動更新；個別讀取可能會看到不同的狀態。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. GetUserCodepage

返回 Encoding.Default.CodePage 而不讀取設定檔設定。

Integer - 目前進程的 Encoding.Default.CodePage。這是.NET 編碼，而不是選定的UO 語音編碼。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `GetUserCodepage`.

讀取目前本地狀態。無包，target，自動更新；個別讀取可能會看到不同的狀態。


## 範例

### 直接來電

```vb
# 直接來電
#
# 返回 Encoding.Default.CodePage 而不讀取設定檔設定。
#
# Integer - 目前進程的 Encoding.Default.CodePage。這是 .NET 編碼，而不是選擇的編碼
# 語音編碼 UO。

Sub Main()
    # 返回 Encoding.Default.CodePage 而不讀取設定檔設定。

    # 返回 Encoding.Default.CodePage 而不讀取設定檔設定。
    UO.Print(UO.GetUserCodepage())
End Sub
```

**參數與執行說明:**

- 返回 Encoding.Default.CodePage 而不讀取設定檔設定。

### 顯式選項

```vb
# 顯式選項
#
# 返回 Encoding.Default.CodePage 而不讀取設定檔設定。
#
# Integer - 目前進程的 Encoding.Default.CodePage。這是 .NET 編碼，而不是選擇的編碼
# 語音編碼 UO。

Sub Main()
    # 返回 Encoding.Default.CodePage 而不讀取設定檔設定。價值取決於環境
    # .NET;不能認為有保證 Windows ANSI。

    # 返回 Encoding.Default.CodePage 而不讀取設定檔設定。該值取決於環境.NET；不能認為有保證 Windows ANSI。
    Dim codepage = UO.GetUserCodepage()
    If codepage = 65001 Then
        UO.Print("UTF-8")
    End If
End Sub
```

**參數與執行說明:**

- 返回 Encoding.Default.CodePage 而不讀取設定檔設定。該值取決於環境.NET；不能認為有保證 Windows ANSI。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 返回 Encoding.Default.CodePage 而不讀取設定檔設定。
#
# Integer - 目前進程的 Encoding.Default.CodePage。這是 .NET 編碼，而不是選擇的編碼
# 語音編碼 UO。

Sub Main()
    # 讀取目前本地狀態。無包，target，自動更新；分開
    # 讀數可以看到不同的狀態。

    # 讀取目前本地狀態。無包，target，自動更新；個別讀取可能會看到不同的狀態。
    Dim before = UO.GetUserCodepage()
    UO.Wait(500)
    Dim after = UO.GetUserCodepage()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**參數與執行說明:**

- 讀取目前本地狀態。無包，target，自動更新；個別讀取可能會看到不同的狀態。

---

[ru](API-UO-GetUserCodepage) · [en](API-UO-GetUserCodepage-en) · [uk](API-UO-GetUserCodepage-uk) · [de](API-UO-GetUserCodepage-de) · [fr](API-UO-GetUserCodepage-fr) · [it](API-UO-GetUserCodepage-it) · [es](API-UO-GetUserCodepage-es) · [zh-tw](API-UO-GetUserCodepage-zh-tw) · [ja](API-UO-GetUserCodepage-ja) · [ko](API-UO-GetUserCodepage-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
