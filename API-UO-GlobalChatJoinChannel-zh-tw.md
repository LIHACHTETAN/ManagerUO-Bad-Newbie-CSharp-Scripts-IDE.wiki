# UO.GlobalChatJoinChannel

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

請求進入全球聊天頻道。

## 完整語法

```text
UO.GlobalChatJoinChannel(ChName:Any) -> Unit
```

## 參數

- `ChName` — 透過 ToString 發送簡訊；儲存為已發送。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- 發送 Send_ChatJoinCommand 並傳入頻道名稱。頻道的存在和進入權限由伺服器決定。單獨讀取本機活動通道的名稱。
- Bridge 在遊戲串流上發送請求。伺服器規則適用；沒有內建的等待確認。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

請求進入全球聊天頻道。

發送 Send_ChatJoinCommand 並傳入頻道名稱。頻道的存在和進入權限由伺服器決定。單獨讀取本機活動通道的名稱。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. GlobalChatJoin

發送 Send_ChatJoinCommand 並傳入頻道名稱。頻道的存在和進入權限由伺服器決定。單獨讀取本機活動通道的名稱。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GlobalChatJoin`.

Bridge 在遊戲串流上發送請求。伺服器規則適用；沒有內建的等待確認。


## 範例

### 直接來電

```vb
# 直接來電
#
# 請求進入全球聊天頻道。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 請求進入全球聊天頻道。

    # 請求進入全球聊天頻道。
    UO.GlobalChatJoinChannel("General")
End Sub
```

**參數與執行說明:**

- 請求進入全球聊天頻道。

### 顯式選項

```vb
# 顯式選項
#
# 請求進入全球聊天頻道。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 發送 Send_ChatJoinCommand 並傳入通道名稱。通道可用性和進入權限
    # 定義伺服器。單獨讀取本機活動通道的名稱。

    # 發送 Send_ChatJoinCommand 並傳入頻道名稱。頻道的存在和進入權限由伺服器決定。單獨讀取本機活動通道的名稱。
    Dim message = "General"
    If UO.IsOnline() Then
        UO.GlobalChatJoinChannel(message)
    End If
End Sub
```

**參數與執行說明:**

- 發送 Send_ChatJoinCommand 並傳入頻道名稱。頻道的存在和進入權限由伺服器決定。單獨讀取本機活動通道的名稱。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 請求進入全球聊天頻道。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # Bridge 在遊戲串流上發送請求。伺服器規則適用；內建等待
    # 沒有確認。

    # Bridge 在遊戲串流上發送請求。伺服器規則適用；沒有內建的等待確認。
    SendText("General")
End Sub

Sub SendText(message)
    # 此範例跳過此處的空白行，而不是 API
    If Len(message) > 0 Then
        UO.GlobalChatJoinChannel(message)
    End If
End Sub
```

**參數與執行說明:**

- Bridge 在遊戲串流上發送請求。伺服器規則適用；沒有內建的等待確認。

---

[ru](API-UO-GlobalChatJoinChannel) · [en](API-UO-GlobalChatJoinChannel-en) · [uk](API-UO-GlobalChatJoinChannel-uk) · [de](API-UO-GlobalChatJoinChannel-de) · [fr](API-UO-GlobalChatJoinChannel-fr) · [it](API-UO-GlobalChatJoinChannel-it) · [es](API-UO-GlobalChatJoinChannel-es) · [zh-tw](API-UO-GlobalChatJoinChannel-zh-tw) · [ja](API-UO-GlobalChatJoinChannel-ja) · [ko](API-UO-GlobalChatJoinChannel-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
