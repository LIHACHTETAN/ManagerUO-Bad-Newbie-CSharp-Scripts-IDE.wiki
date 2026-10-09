# UO.UseSelfPaperdollScroll

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

使用目前字符，通常顯示 paperdoll。

## 完整語法

```text
UO.UseSelfPaperdollScroll() -> Unit
```

## 參數

沒有參數。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- ExecuteClientApiCompatibility 呼叫 bridge.UseObject(bridge.Self)。無需單獨讀取或按下 paperdoll 元件；這是 UseObject 對 self 的正常請求。
- 在範例中，WAIT 僅指定腳本暫停；暫停的結束並不能證明伺服器已經完成了請求。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

使用目前字符，通常顯示 paperdoll。

ExecuteClientApiCompatibility 呼叫 bridge.UseObject(bridge.Self)。無需單獨讀取或按下 paperdoll 元件；這是 UseObject 對 self 的正常請求。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. UseObject

ExecuteClientApiCompatibility 呼叫 bridge.UseObject(bridge.Self)。無需單獨讀取或按下 paperdoll 元件；這是 UseObject 對 self 的正常請求。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `UseObject`.

在範例中，WAIT 僅指定腳本暫停；暫停的結束並不能證明伺服器已經完成了請求。


## 範例

### 直接來電

```vb
# 直接來電
#
# 使用目前字符，通常顯示 paperdoll。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 使用目前字符，通常顯示 paperdoll。

    # 使用目前字符，通常顯示 paperdoll。
    UO.UseSelfPaperdollScroll()
End Sub
```

**參數與執行說明:**

- 使用目前字符，通常顯示 paperdoll。

### 顯式選項

```vb
# 顯式選項
#
# 使用目前字符，通常顯示 paperdoll。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # ExecuteClientApiCompatibility 呼叫 bridge.UseObject(bridge.Self)。無需單獨閱讀
    # 或按元素paperdoll；這是 UseObject 對 self 的正常請求。

    # ExecuteClientApiCompatibility 呼叫 bridge.UseObject(bridge.Self)。無需單獨讀取或按下 paperdoll 元件；這是 UseObject 對 self 的正常請求。
    If UO.Self() <> 0 Then
        UO.UseSelfPaperdollScroll()
    End If
End Sub
```

**參數與執行說明:**

- ExecuteClientApiCompatibility 呼叫 bridge.UseObject(bridge.Self)。無需單獨讀取或按下 paperdoll 元件；這是 UseObject 對 self 的正常請求。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 使用目前字符，通常顯示 paperdoll。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 在範例中，WAIT 僅指定腳本暫停；暫停結束並不證明請求已完成
    # 伺服器。

    # 在範例中，WAIT 僅指定腳本暫停；暫停的結束並不能證明伺服器已經完成了請求。
    UO.UseSelfPaperdollScroll()
    UO.Wait(500)
    UO.Print(UO.Name())
End Sub
```

**參數與執行說明:**

- 在範例中，WAIT 僅指定腳本暫停；暫停的結束並不能證明伺服器已經完成了請求。

---

[ru](API-UO-UseSelfPaperdollScroll) · [en](API-UO-UseSelfPaperdollScroll-en) · [uk](API-UO-UseSelfPaperdollScroll-uk) · [de](API-UO-UseSelfPaperdollScroll-de) · [fr](API-UO-UseSelfPaperdollScroll-fr) · [it](API-UO-UseSelfPaperdollScroll-it) · [es](API-UO-UseSelfPaperdollScroll-es) · [zh-tw](API-UO-UseSelfPaperdollScroll-zh-tw) · [ja](API-UO-UseSelfPaperdollScroll-ja) · [ko](API-UO-UseSelfPaperdollScroll-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
