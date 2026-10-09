# UO.GlobalChatChannelsList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

Bridge 返回 ChatManager.Channels.Keys.OrderBy(name => name)。

## 完整語法

```text
UO.GlobalChatChannelsList() -> Any
```

## 參數

沒有參數。

## 傳回值

Array 行通道名稱，依名稱排序。空的本機表會產生空數組。

## 行為

- Bridge 返回 ChatManager.Channels.Keys.OrderBy(name => name)。該列表對於客戶端來說是已知的，並且在伺服器更新之前可能不完整。
- 讀取目前本地狀態。無包，target，自動更新；個別讀取可能會看到不同的狀態。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

Bridge 返回 ChatManager.Channels.Keys.OrderBy(name => name)。

Bridge 返回 ChatManager.Channels.Keys.OrderBy(name => name)。該列表對於客戶端來說是已知的，並且在伺服器更新之前可能不完整。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. GlobalChatChannels

Bridge 返回 ChatManager.Channels.Keys.OrderBy(name => name)。該列表對於客戶端來說是已知的，並且在伺服器更新之前可能不完整。

Array 行通道名稱，依名稱排序。空的本機表會產生空數組。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GlobalChatChannels`.

讀取目前本地狀態。無包，target，自動更新；個別讀取可能會看到不同的狀態。


## 範例

### 直接來電

```vb
# 直接來電
#
# Bridge 返回 ChatManager.Channels.Keys.OrderBy(name => name)。
#
# Array 行通道名稱，依名稱排序。一個空的本地表會產生一個空的
# 數組。

Sub Main()
    # Bridge 返回 ChatManager.Channels.Keys.OrderBy(name => name)。

    # Bridge 返回 ChatManager.Channels.Keys.OrderBy(name => name)。
    Dim channels = UO.GlobalChatChannelsList()
    UO.Print(UO.GetArrayLength(channels))
End Sub
```

**參數與執行說明:**

- Bridge 返回 ChatManager.Channels.Keys.OrderBy(name => name)。

### 顯式選項

```vb
# 顯式選項
#
# Bridge 返回 ChatManager.Channels.Keys.OrderBy(name => name)。
#
# Array 行通道名稱，依名稱排序。一個空的本地表會產生一個空的
# 數組。

Sub Main()
    # Bridge 返回 ChatManager.Channels.Keys.OrderBy(name => name)。該清單為客戶所知並且
    # 可能要等到伺服器更新後才能完成。

    # Bridge 返回 ChatManager.Channels.Keys.OrderBy(name => name)。該列表對於客戶端來說是已知的，並且在伺服器更新之前可能不完整。
    Dim channels = UO.GlobalChatChannelsList()
    If UO.GetArrayLength(channels) > 0 Then
        UO.Print(channels[0])
    End If
End Sub
```

**參數與執行說明:**

- Bridge 返回 ChatManager.Channels.Keys.OrderBy(name => name)。該列表對於客戶端來說是已知的，並且在伺服器更新之前可能不完整。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# Bridge 返回 ChatManager.Channels.Keys.OrderBy(name => name)。
#
# Array 行通道名稱，依名稱排序。一個空的本地表會產生一個空的
# 數組。

Sub Main()
    # 讀取目前本地狀態。無包，target，自動更新；分開
    # 讀數可以看到不同的狀態。

    # 讀取目前本地狀態。無包，target，自動更新；個別讀取可能會看到不同的狀態。
    Dim before = UO.GlobalChatChannelsList()
    UO.Wait(500)
    Dim after = UO.GlobalChatChannelsList()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**參數與執行說明:**

- 讀取目前本地狀態。無包，target，自動更新；個別讀取可能會看到不同的狀態。

---

[ru](API-UO-GlobalChatChannelsList) · [en](API-UO-GlobalChatChannelsList-en) · [uk](API-UO-GlobalChatChannelsList-uk) · [de](API-UO-GlobalChatChannelsList-de) · [fr](API-UO-GlobalChatChannelsList-fr) · [it](API-UO-GlobalChatChannelsList-it) · [es](API-UO-GlobalChatChannelsList-es) · [zh-tw](API-UO-GlobalChatChannelsList-zh-tw) · [ja](API-UO-GlobalChatChannelsList-ja) · [ko](API-UO-GlobalChatChannelsList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
