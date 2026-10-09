# UO.ReqVirtuesGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

請求角色的美德視窗。

## 完整語法

```text
UO.ReqVirtuesGump() -> Unit
```

## 參數

沒有參數。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- RequestVirtuesGump 與 Player 召喚 ReplyGump，其中 gumpID=0x1CD、button=1 和 serial 角色。沒有Player就沒有要求。
- 在範例中，WAIT 僅指定腳本暫停；暫停的結束並不能證明伺服器已經完成了請求。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

請求角色的美德視窗。

RequestVirtuesGump 與 Player 召喚 ReplyGump，其中 gumpID=0x1CD、button=1 和 serial 角色。沒有Player就沒有要求。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. RequestVirtuesGump

RequestVirtuesGump 與 Player 召喚 ReplyGump，其中 gumpID=0x1CD、button=1 和 serial 角色。沒有Player就沒有要求。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `RequestVirtuesGump`.

在範例中，WAIT 僅指定腳本暫停；暫停的結束並不能證明伺服器已經完成了請求。


## 範例

### 直接來電

```vb
# 直接來電
#
# 請求角色的美德視窗。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 請求角色的美德視窗。

    # 請求角色的美德視窗。
    UO.ReqVirtuesGump()
End Sub
```

**參數與執行說明:**

- 請求角色的美德視窗。

### 顯式選項

```vb
# 顯式選項
#
# 請求角色的美德視窗。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # RequestVirtuesGump 與 Player 呼叫 ReplyGump，其中 gumpID=0x1CD、button=1 和 serial
    # 性格。沒有 Player 就沒有請求。

    # RequestVirtuesGump 與 Player 召喚 ReplyGump，其中 gumpID=0x1CD、button=1 和 serial 角色。沒有Player就沒有要求。
    If UO.Self() <> 0 Then
        UO.ReqVirtuesGump()
    End If
End Sub
```

**參數與執行說明:**

- RequestVirtuesGump 與 Player 召喚 ReplyGump，其中 gumpID=0x1CD、button=1 和 serial 角色。沒有Player就沒有要求。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 請求角色的美德視窗。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 在範例中，WAIT 僅指定腳本暫停；暫停結束並不證明請求已完成
    # 伺服器。

    # 在範例中，WAIT 僅指定腳本暫停；暫停的結束並不能證明伺服器已經完成了請求。
    UO.ReqVirtuesGump()
    UO.Wait(500)
    UO.Print(UO.GetGumpsCount())
End Sub
```

**參數與執行說明:**

- 在範例中，WAIT 僅指定腳本暫停；暫停的結束並不能證明伺服器已經完成了請求。

---

[ru](API-UO-ReqVirtuesGump) · [en](API-UO-ReqVirtuesGump-en) · [uk](API-UO-ReqVirtuesGump-uk) · [de](API-UO-ReqVirtuesGump-de) · [fr](API-UO-ReqVirtuesGump-fr) · [it](API-UO-ReqVirtuesGump-it) · [es](API-UO-ReqVirtuesGump-es) · [zh-tw](API-UO-ReqVirtuesGump-zh-tw) · [ja](API-UO-ReqVirtuesGump-ja) · [ko](API-UO-ReqVirtuesGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
