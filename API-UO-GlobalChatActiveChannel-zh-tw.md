# UO.GlobalChatActiveChannel

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

讀數為 ChatManager.CurrentChannelName。

## 完整語法

```text
UO.GlobalChatActiveChannel() -> Any
```

## 參數

沒有參數。

## 傳回值

String - CurrentChannelName 或空白行（如果未選擇頻道）。

## 行為

- 讀數為 ChatManager.CurrentChannelName。空白行－沒有名稱，沒有錯誤代碼；通道本身未進入。
- 讀取目前本地狀態。無包，target，自動更新；個別讀取可能會看到不同的狀態。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

讀數為 ChatManager.CurrentChannelName。

讀數為 ChatManager.CurrentChannelName。空白行－沒有名稱，沒有錯誤代碼；通道本身未進入。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. GlobalChatActiveChannel

讀數為 ChatManager.CurrentChannelName。空白行－沒有名稱，沒有錯誤代碼；通道本身未進入。

String - CurrentChannelName 或空白行（如果未選擇頻道）。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GlobalChatActiveChannel`.

讀取目前本地狀態。無包，target，自動更新；個別讀取可能會看到不同的狀態。


## 範例

### 直接來電

```vb
# 直接來電
#
# 讀數為 ChatManager.CurrentChannelName。
#
# String - CurrentChannelName 或空白行（如果未選擇頻道）。

Sub Main()
    # 讀數為 ChatManager.CurrentChannelName。

    # 讀數為 ChatManager.CurrentChannelName。
    UO.Print(UO.GlobalChatActiveChannel())
End Sub
```

**參數與執行說明:**

- 讀數為 ChatManager.CurrentChannelName。

### 顯式選項

```vb
# 顯式選項
#
# 讀數為 ChatManager.CurrentChannelName。
#
# String - CurrentChannelName 或空白行（如果未選擇頻道）。

Sub Main()
    # 讀數為 ChatManager.CurrentChannelName。空白行－沒有名稱，沒有錯誤代碼；入口到
    # 通道本身不被執行。

    # 讀數為 ChatManager.CurrentChannelName。空白行－沒有名稱，沒有錯誤代碼；通道本身未進入。
    Dim channel = UO.GlobalChatActiveChannel()
    If Len(channel) > 0 Then
        UO.Print(channel)
    End If
End Sub
```

**參數與執行說明:**

- 讀數為 ChatManager.CurrentChannelName。空白行－沒有名稱，沒有錯誤代碼；通道本身未進入。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 讀數為 ChatManager.CurrentChannelName。
#
# String - CurrentChannelName 或空白行（如果未選擇頻道）。

Sub Main()
    # 讀取目前本地狀態。無包，target，自動更新；分開
    # 讀數可以看到不同的狀態。

    # 讀取目前本地狀態。無包，target，自動更新；個別讀取可能會看到不同的狀態。
    Dim before = UO.GlobalChatActiveChannel()
    UO.Wait(500)
    Dim after = UO.GlobalChatActiveChannel()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**參數與執行說明:**

- 讀取目前本地狀態。無包，target，自動更新；個別讀取可能會看到不同的狀態。

---

[ru](API-UO-GlobalChatActiveChannel) · [en](API-UO-GlobalChatActiveChannel-en) · [uk](API-UO-GlobalChatActiveChannel-uk) · [de](API-UO-GlobalChatActiveChannel-de) · [fr](API-UO-GlobalChatActiveChannel-fr) · [it](API-UO-GlobalChatActiveChannel-it) · [es](API-UO-GlobalChatActiveChannel-es) · [zh-tw](API-UO-GlobalChatActiveChannel-zh-tw) · [ja](API-UO-GlobalChatActiveChannel-ja) · [ko](API-UO-GlobalChatActiveChannel-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
