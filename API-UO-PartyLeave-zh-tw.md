# UO.PartyLeave

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

請求當前角色離開隊伍。

## 完整語法

```text
UO.PartyLeave() -> Unit
```

## 參數

沒有參數。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- PartyLeave 在 Player 存在的情況下導致 GameActions.RequestPartyQuit(_world.Player)；沒有 Player 它不會發送任何內容。
- 在範例中，WAIT 僅指定腳本暫停；暫停的結束並不能證明伺服器已經完成了請求。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

請求當前角色離開隊伍。

PartyLeave 在 Player 存在的情況下導致 GameActions.RequestPartyQuit(_world.Player)；沒有 Player 它不會發送任何內容。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. PartyLeave

PartyLeave 在 Player 存在的情況下導致 GameActions.RequestPartyQuit(_world.Player)；沒有 Player 它不會發送任何內容。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `PartyLeave`.

在範例中，WAIT 僅指定腳本暫停；暫停的結束並不能證明伺服器已經完成了請求。


## 範例

### 直接來電

```vb
# 直接來電
#
# 請求當前角色離開隊伍。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 請求當前角色離開隊伍。

    # 請求當前角色離開隊伍。
    UO.PartyLeave()
End Sub
```

**參數與執行說明:**

- 請求當前角色離開隊伍。

### 顯式選項

```vb
# 顯式選項
#
# 請求當前角色離開隊伍。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # PartyLeave 在存在 Player 的情況下會導致 GameActions.RequestPartyQuit(_world.Player)；不含Player
    # 不發送任何內容。

    # PartyLeave 在 Player 存在的情況下導致 GameActions.RequestPartyQuit(_world.Player)；沒有 Player 它不會發送任何內容。
    If UO.InParty() Then
        UO.PartyLeave()
    End If
End Sub
```

**參數與執行說明:**

- PartyLeave 在 Player 存在的情況下導致 GameActions.RequestPartyQuit(_world.Player)；沒有 Player 它不會發送任何內容。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 請求當前角色離開隊伍。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 在範例中，WAIT 僅指定腳本暫停；暫停結束並不證明請求已完成
    # 伺服器。

    # 在範例中，WAIT 僅指定腳本暫停；暫停的結束並不能證明伺服器已經完成了請求。
    UO.PartyLeave()
    UO.Wait(500)
    UO.Print(UO.InParty())
End Sub
```

**參數與執行說明:**

- 在範例中，WAIT 僅指定腳本暫停；暫停的結束並不能證明伺服器已經完成了請求。

---

[ru](API-UO-PartyLeave) · [en](API-UO-PartyLeave-en) · [uk](API-UO-PartyLeave-uk) · [de](API-UO-PartyLeave-de) · [fr](API-UO-PartyLeave-fr) · [it](API-UO-PartyLeave-it) · [es](API-UO-PartyLeave-es) · [zh-tw](API-UO-PartyLeave-zh-tw) · [ja](API-UO-PartyLeave-ja) · [ko](API-UO-PartyLeave-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
