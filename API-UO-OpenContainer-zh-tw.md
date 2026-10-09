# UO.OpenContainer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

請求打開容器。

## 完整語法

```text
UO.OpenContainer(id:Any) -> Unit
UO.OpenContainer(id:Any, timeout:Any) -> Unit
```

## 參數

- `id` — Serial/ID 物件：Integer、數字/hex 字串或已建立的別名，例如 "lasttarget"。這不是 graphic/type。在採取行動之前檢查裝載的物體。
- `timeout` — 可選Integer，毫秒；預設0。負值不會增加預期。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- 只有當 timeout>0 時，Bridge.OpenContainer 呼叫 UseObject(id)，然後呼叫 Wait(timeout)。停頓是固定的；不檢查容器的存在/內容。
- 沒有 timeout 就沒有暫停。暫停結束不應被視為內容已開啟或完全載入的證據。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. OpenContainer

請求打開容器。

只有當 timeout>0 時，Bridge.OpenContainer 呼叫 UseObject(id)，然後呼叫 Wait(timeout)。停頓是固定的；不檢查容器的存在/內容。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `OpenContainer`.

#### 2. OpenContainer

只有當 timeout>0 時，Bridge.OpenContainer 呼叫 UseObject(id)，然後呼叫 Wait(timeout)。停頓是固定的；不檢查容器的存在/內容。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `OpenContainer`.

沒有 timeout 就沒有暫停。暫停結束不應被視為內容已開啟或完全載入的證據。


## 範例

### 直接來電

```vb
# 直接來電
#
# 請求打開容器。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 請求打開容器。

    # 請求打開容器。
    UO.OpenContainer("lasttarget")
End Sub
```

**參數與執行說明:**

- 請求打開容器。

### 顯式選項

```vb
# 顯式選項
#
# 請求打開容器。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 只有當 timeout>0 時，Bridge.OpenContainer 呼叫 UseObject(id)，然後呼叫 Wait(timeout)。暫停
    # 固定的；不檢查容器的存在/內容。

    # 只有當 timeout>0 時，Bridge.OpenContainer 呼叫 UseObject(id)，然後呼叫 Wait(timeout)。停頓是固定的；不檢查容器的存在/內容。
    If UO.Exists("lasttarget") Then
        UO.OpenContainer("lasttarget", 1000)
    End If
End Sub
```

**參數與執行說明:**

- 只有當 timeout>0 時，Bridge.OpenContainer 呼叫 UseObject(id)，然後呼叫 Wait(timeout)。停頓是固定的；不檢查容器的存在/內容。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 請求打開容器。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 沒有 timeout 就沒有暫停。暫停的結束不應被視為開始或完成的證據
    # 下載內容。

    # 沒有 timeout 就沒有暫停。暫停結束不應被視為內容已開啟或完全載入的證據。
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.OpenContainer(id, 1000)
        UO.Print(UO.GetName(id))
    End If
End Sub
```

**參數與執行說明:**

- 沒有 timeout 就沒有暫停。暫停結束不應被視為內容已開啟或完全載入的證據。

---

[ru](API-UO-OpenContainer) · [en](API-UO-OpenContainer-en) · [uk](API-UO-OpenContainer-uk) · [de](API-UO-OpenContainer-de) · [fr](API-UO-OpenContainer-fr) · [it](API-UO-OpenContainer-it) · [es](API-UO-OpenContainer-es) · [zh-tw](API-UO-OpenContainer-zh-tw) · [ja](API-UO-OpenContainer-ja) · [ko](API-UO-OpenContainer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
