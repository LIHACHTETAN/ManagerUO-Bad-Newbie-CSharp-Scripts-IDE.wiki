# UO.GlobalChatLeaveChannel

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

請求離開全球聊天頻道。

## 完整語法

```text
UO.GlobalChatLeaveChannel() -> Unit
```

## 參數

沒有參數。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- GlobalChatLeave 發送 Send_ChatLeaveChannelCommand。聊天資料處理完畢後，本地頻道名稱會改變。
- 在範例中，WAIT 僅指定腳本暫停；暫停的結束並不能證明伺服器已經完成了請求。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

請求離開全球聊天頻道。

GlobalChatLeave 發送 Send_ChatLeaveChannelCommand。聊天資料處理完畢後，本地頻道名稱會改變。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. GlobalChatLeave

GlobalChatLeave 發送 Send_ChatLeaveChannelCommand。聊天資料處理完畢後，本地頻道名稱會改變。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GlobalChatLeave`.

在範例中，WAIT 僅指定腳本暫停；暫停的結束並不能證明伺服器已經完成了請求。


## 範例

### 直接來電

```vb
# 直接來電
#
# 請求離開全球聊天頻道。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 請求離開全球聊天頻道。

    # 請求離開全球聊天頻道。
    UO.GlobalChatLeaveChannel()
End Sub
```

**參數與執行說明:**

- 請求離開全球聊天頻道。

### 顯式選項

```vb
# 顯式選項
#
# 請求離開全球聊天頻道。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # GlobalChatLeave 發送 Send_ChatLeaveChannelCommand。本地頻道名稱將在之後更改
    # 處理聊天資料。

    # GlobalChatLeave 發送 Send_ChatLeaveChannelCommand。聊天資料處理完畢後，本地頻道名稱會改變。
    UO.Print(UO.GlobalChatActiveChannel())
    UO.GlobalChatLeaveChannel()
End Sub
```

**參數與執行說明:**

- GlobalChatLeave 發送 Send_ChatLeaveChannelCommand。聊天資料處理完畢後，本地頻道名稱會改變。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 請求離開全球聊天頻道。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 在範例中，WAIT 僅指定腳本暫停；暫停結束並不證明請求已完成
    # 伺服器。

    # 在範例中，WAIT 僅指定腳本暫停；暫停的結束並不能證明伺服器已經完成了請求。
    UO.GlobalChatLeaveChannel()
    UO.Wait(500)
    UO.Print(UO.GlobalChatActiveChannel())
End Sub
```

**參數與執行說明:**

- 在範例中，WAIT 僅指定腳本暫停；暫停的結束並不能證明伺服器已經完成了請求。

---

[ru](API-UO-GlobalChatLeaveChannel) · [en](API-UO-GlobalChatLeaveChannel-en) · [uk](API-UO-GlobalChatLeaveChannel-uk) · [de](API-UO-GlobalChatLeaveChannel-de) · [fr](API-UO-GlobalChatLeaveChannel-fr) · [it](API-UO-GlobalChatLeaveChannel-it) · [es](API-UO-GlobalChatLeaveChannel-es) · [zh-tw](API-UO-GlobalChatLeaveChannel-zh-tw) · [ja](API-UO-GlobalChatLeaveChannel-ja) · [ko](API-UO-GlobalChatLeaveChannel-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
