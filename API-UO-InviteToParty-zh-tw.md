# UO.InviteToParty

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

請求角色加入群組的邀請。

## 完整語法

```text
UO.InviteToParty(ObjID:Any) -> Unit
```

## 參數

- `id` — Serial/ID 物件：Integer、數字/hex 字串或已建立的別名，例如 "lasttarget"。這不是 graphic/type。在採取行動之前檢查裝載的物體。
- `ObjID` — Serial/ID 物件：Integer、數字/hex 字串或已建立的別名，例如 "lasttarget"。這不是 graphic/type。在採取行動之前檢查裝載的物體。
- `serialOrName` — Serial/ID 物件：Integer、數字/hex 字串或已建立的別名，例如 "lasttarget"。這不是 graphic/type。在採取行動之前檢查裝載的物體。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- PartyInvite 將 serial 放入 _manager.QueueTarget，然後呼叫 RequestPartyInviteByTarget。首先，準備目標隊列，然後發送邀請請求。
- Bridge 在遊戲串流上發送請求。伺服器規則適用；沒有內建的等待確認。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

請求角色加入群組的邀請。

PartyInvite 將 serial 放入 _manager.QueueTarget，然後呼叫 RequestPartyInviteByTarget。首先，準備目標隊列，然後發送邀請請求。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. PartyInvite

PartyInvite 將 serial 放入 _manager.QueueTarget，然後呼叫 RequestPartyInviteByTarget。首先，準備目標隊列，然後發送邀請請求。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `PartyInvite`.

Bridge 在遊戲串流上發送請求。伺服器規則適用；沒有內建的等待確認。


## 範例

### 直接來電

```vb
# 直接來電
#
# 請求角色加入群組的邀請。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 請求角色加入群組的邀請。

    # 請求角色加入群組的邀請。
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.InviteToParty(id)
    End If
End Sub
```

**參數與執行說明:**

- 請求角色加入群組的邀請。

### 顯式選項

```vb
# 顯式選項
#
# 請求角色加入群組的邀請。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # PartyInvite 將 serial 放入 _manager.QueueTarget，然後調用
    # RequestPartyInviteByTarget。首先準備好目標隊列，然後發送請求
    # 邀請函。

    # PartyInvite 將 serial 放入 _manager.QueueTarget，然後呼叫 RequestPartyInviteByTarget。首先，準備目標隊列，然後發送邀請請求。
    Dim id = UO.GetSerial("self")
    If UO.Exists(id) Then
        UO.InviteToParty(id)
    End If
End Sub
```

**參數與執行說明:**

- PartyInvite 將 serial 放入 _manager.QueueTarget，然後呼叫 RequestPartyInviteByTarget。首先，準備目標隊列，然後發送邀請請求。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 請求角色加入群組的邀請。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # Bridge 在遊戲串流上發送請求。伺服器規則適用；內建等待
    # 沒有確認。

    # Bridge 在遊戲串流上發送請求。伺服器規則適用；沒有內建的等待確認。
    ApplyToLoaded(UO.GetSerial("lasttarget"))
End Sub

Sub ApplyToLoaded(id)
    # Exists 只檢查本地物件載入
    If UO.Exists(id) Then
        UO.InviteToParty(id)
    End If
End Sub
```

**參數與執行說明:**

- Bridge 在遊戲串流上發送請求。伺服器規則適用；沒有內建的等待確認。

---

[ru](API-UO-InviteToParty) · [en](API-UO-InviteToParty-en) · [uk](API-UO-InviteToParty-uk) · [de](API-UO-InviteToParty-de) · [fr](API-UO-InviteToParty-fr) · [it](API-UO-InviteToParty-it) · [es](API-UO-InviteToParty-es) · [zh-tw](API-UO-InviteToParty-zh-tw) · [ja](API-UO-InviteToParty-ja) · [ko](API-UO-InviteToParty-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
