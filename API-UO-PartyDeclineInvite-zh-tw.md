# UO.PartyDeclineInvite

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

拒絕已儲存的群組邀請。

## 完整語法

```text
UO.PartyDeclineInvite() -> Unit
```

## 參數

沒有參數。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- PartyDeclineInvite 如果 Party.Inviter 非零，則傳送 Send_PartyDecline 並清除 Inviter。沒有邀請就沒有行動。
- 在範例中，WAIT 僅指定腳本暫停；暫停的結束並不能證明伺服器已經完成了請求。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

拒絕已儲存的群組邀請。

PartyDeclineInvite 如果 Party.Inviter 非零，則傳送 Send_PartyDecline 並清除 Inviter。沒有邀請就沒有行動。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. PartyDeclineInvite

PartyDeclineInvite 如果 Party.Inviter 非零，則傳送 Send_PartyDecline 並清除 Inviter。沒有邀請就沒有行動。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `PartyDeclineInvite`.

在範例中，WAIT 僅指定腳本暫停；暫停的結束並不能證明伺服器已經完成了請求。


## 範例

### 直接來電

```vb
# 直接來電
#
# 拒絕已儲存的群組邀請。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 拒絕已儲存的群組邀請。

    # 拒絕已儲存的群組邀請。
    UO.PartyDeclineInvite()
End Sub
```

**參數與執行說明:**

- 拒絕已儲存的群組邀請。

### 顯式選項

```vb
# 顯式選項
#
# 拒絕已儲存的群組邀請。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # PartyDeclineInvite 如果 Party.Inviter 非零，則傳送 Send_PartyDecline 並清除 Inviter。
    # 沒有邀請就沒有行動。

    # PartyDeclineInvite 如果 Party.Inviter 非零，則傳送 Send_PartyDecline 並清除 Inviter。沒有邀請就沒有行動。
    UO.PartyDeclineInvite()
    UO.Print(UO.InParty())
End Sub
```

**參數與執行說明:**

- PartyDeclineInvite 如果 Party.Inviter 非零，則傳送 Send_PartyDecline 並清除 Inviter。沒有邀請就沒有行動。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 拒絕已儲存的群組邀請。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 在範例中，WAIT 僅指定腳本暫停；暫停結束並不證明請求已完成
    # 伺服器。

    # 在範例中，WAIT 僅指定腳本暫停；暫停的結束並不能證明伺服器已經完成了請求。
    UO.PartyDeclineInvite()
    UO.Wait(500)
    UO.Print(UO.GetArrayLength(UO.PartyMembersList()))
End Sub
```

**參數與執行說明:**

- 在範例中，WAIT 僅指定腳本暫停；暫停的結束並不能證明伺服器已經完成了請求。

---

[ru](API-UO-PartyDeclineInvite) · [en](API-UO-PartyDeclineInvite-en) · [uk](API-UO-PartyDeclineInvite-uk) · [de](API-UO-PartyDeclineInvite-de) · [fr](API-UO-PartyDeclineInvite-fr) · [it](API-UO-PartyDeclineInvite-it) · [es](API-UO-PartyDeclineInvite-es) · [zh-tw](API-UO-PartyDeclineInvite-zh-tw) · [ja](API-UO-PartyDeclineInvite-ja) · [ko](API-UO-PartyDeclineInvite-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
