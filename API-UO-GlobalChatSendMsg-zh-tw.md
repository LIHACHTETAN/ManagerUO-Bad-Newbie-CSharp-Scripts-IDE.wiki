# UO.GlobalChatSendMsg

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

向全域聊天發送訊息。

## 完整語法

```text
UO.GlobalChatSendMsg(MsgText:Any) -> Unit
```

## 參數

- `MsgText` — 透過 ToString 發送簡訊；儲存為已發送。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- 發送 Send_ChatMessageCommand 以及傳輸的文字。通道使用客戶端/伺服器聊天狀態；團隊本身不選擇頻道。
- Bridge 在遊戲串流上發送請求。伺服器規則適用；沒有內建的等待確認。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

向全域聊天發送訊息。

發送 Send_ChatMessageCommand 以及傳輸的文字。通道使用客戶端/伺服器聊天狀態；團隊本身不選擇頻道。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. GlobalChatSend

發送 Send_ChatMessageCommand 以及傳輸的文字。通道使用客戶端/伺服器聊天狀態；團隊本身不選擇頻道。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GlobalChatSend`.

Bridge 在遊戲串流上發送請求。伺服器規則適用；沒有內建的等待確認。


## 範例

### 直接來電

```vb
# 直接來電
#
# 向全域聊天發送訊息。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 向全域聊天發送訊息。

    # 向全域聊天發送訊息。
    UO.GlobalChatSendMsg("Hello")
End Sub
```

**參數與執行說明:**

- 向全域聊天發送訊息。

### 顯式選項

```vb
# 顯式選項
#
# 向全域聊天發送訊息。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 發送 Send_ChatMessageCommand 以及傳輸的文字。頻道使用聊天狀態
    # 客戶端/伺服器；團隊本身不選擇管道。

    # 發送 Send_ChatMessageCommand 以及傳輸的文字。通道使用客戶端/伺服器聊天狀態；團隊本身不選擇頻道。
    Dim message = "Hello"
    If UO.IsOnline() Then
        UO.GlobalChatSendMsg(message)
    End If
End Sub
```

**參數與執行說明:**

- 發送 Send_ChatMessageCommand 以及傳輸的文字。通道使用客戶端/伺服器聊天狀態；團隊本身不選擇頻道。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 向全域聊天發送訊息。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # Bridge 在遊戲串流上發送請求。伺服器規則適用；內建等待
    # 沒有確認。

    # Bridge 在遊戲串流上發送請求。伺服器規則適用；沒有內建的等待確認。
    SendText("Hello")
End Sub

Sub SendText(message)
    # 此範例跳過此處的空白行，而不是 API
    If Len(message) > 0 Then
        UO.GlobalChatSendMsg(message)
    End If
End Sub
```

**參數與執行說明:**

- Bridge 在遊戲串流上發送請求。伺服器規則適用；沒有內建的等待確認。

---

[ru](API-UO-GlobalChatSendMsg) · [en](API-UO-GlobalChatSendMsg-en) · [uk](API-UO-GlobalChatSendMsg-uk) · [de](API-UO-GlobalChatSendMsg-de) · [fr](API-UO-GlobalChatSendMsg-fr) · [it](API-UO-GlobalChatSendMsg-it) · [es](API-UO-GlobalChatSendMsg-es) · [zh-tw](API-UO-GlobalChatSendMsg-zh-tw) · [ja](API-UO-GlobalChatSendMsg-ja) · [ko](API-UO-GlobalChatSendMsg-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
