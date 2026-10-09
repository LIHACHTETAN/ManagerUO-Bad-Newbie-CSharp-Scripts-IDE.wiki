# UO.Resend

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

發送重新同步世界的請求。

## 完整語法

```text
UO.Resend() -> Unit
```

## 參數

沒有參數。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- Resync 在遊戲串流上傳送 NetClient.Socket.Send_Resync。這是更新請求，而不是重新連接或已收到資料的確認。
- 在範例中，WAIT 僅指定腳本暫停；暫停的結束並不能證明伺服器已經完成了請求。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

發送重新同步世界的請求。

Resync 在遊戲串流上傳送 NetClient.Socket.Send_Resync。這是更新請求，而不是重新連接或已收到資料的確認。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. Resync

Resync 在遊戲串流上傳送 NetClient.Socket.Send_Resync。這是更新請求，而不是重新連接或已收到資料的確認。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `Resync`.

在範例中，WAIT 僅指定腳本暫停；暫停的結束並不能證明伺服器已經完成了請求。


## 範例

### 直接來電

```vb
# 直接來電
#
# 發送重新同步世界的請求。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 發送重新同步世界的請求。

    # 發送重新同步世界的請求。
    UO.Resend()
End Sub
```

**參數與執行說明:**

- 發送重新同步世界的請求。

### 顯式選項

```vb
# 顯式選項
#
# 發送重新同步世界的請求。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # Resync 在遊戲串流上傳送 NetClient.Socket.Send_Resync。這是更新請求，而不是
    # 重新連線並且無法確認收到資料。

    # Resync 在遊戲串流上傳送 NetClient.Socket.Send_Resync。這是更新請求，而不是重新連接或已收到資料的確認。
    If UO.IsOnline() Then
        UO.Resend()
    End If
End Sub
```

**參數與執行說明:**

- Resync 在遊戲串流上傳送 NetClient.Socket.Send_Resync。這是更新請求，而不是重新連接或已收到資料的確認。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 發送重新同步世界的請求。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 在範例中，WAIT 僅指定腳本暫停；暫停結束並不證明請求已完成
    # 伺服器。

    # 在範例中，WAIT 僅指定腳本暫停；暫停的結束並不能證明伺服器已經完成了請求。
    UO.Resend()
    UO.Wait(500)
    UO.Print(UO.GetX())
End Sub
```

**參數與執行說明:**

- 在範例中，WAIT 僅指定腳本暫停；暫停的結束並不能證明伺服器已經完成了請求。

---

[ru](API-UO-Resend) · [en](API-UO-Resend-en) · [uk](API-UO-Resend-uk) · [de](API-UO-Resend-de) · [fr](API-UO-Resend-fr) · [it](API-UO-Resend-it) · [es](API-UO-Resend-es) · [zh-tw](API-UO-Resend-zh-tw) · [ja](API-UO-Resend-ja) · [ko](API-UO-Resend-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
