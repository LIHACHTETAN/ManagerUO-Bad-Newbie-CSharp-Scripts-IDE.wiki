# UO.PartyPrivateMessageTo

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

向群組成員發送私人訊息。

## 完整語法

```text
UO.PartyPrivateMessageTo(ObjID:Any, Msg:Any) -> Unit
```

## 參數

- `ObjID` — Serial/ID 物件：Integer、數字/hex 字串或已建立的別名，例如 "lasttarget"。這不是 graphic/type。在採取行動之前檢查裝載的物體。
- `Msg` — 透過 ToString 發送簡訊；儲存為已發送。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- PartySay 接收 Text(1) 和 Arg(0); GameActions.SayParty(text, serial) 將訊息尋址到發送的 serial。順序是先ObjID，再Msg。
- Bridge 在遊戲串流上發送請求。伺服器規則適用；沒有內建的等待確認。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

向群組成員發送私人訊息。

PartySay 接收 Text(1) 和 Arg(0); GameActions.SayParty(text, serial) 將訊息尋址到發送的 serial。順序是先ObjID，再Msg。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. PartySay

PartySay 接收 Text(1) 和 Arg(0); GameActions.SayParty(text, serial) 將訊息尋址到發送的 serial。順序是先ObjID，再Msg。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `PartySay`.

Bridge 在遊戲串流上發送請求。伺服器規則適用；沒有內建的等待確認。


## 範例

### 直接來電

```vb
# 直接來電
#
# 向群組成員發送私人訊息。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 向群組成員發送私人訊息。

    # 向群組成員發送私人訊息。
    UO.PartyPrivateMessageTo("lasttarget", "Ready")
End Sub
```

**參數與執行說明:**

- 向群組成員發送私人訊息。

### 顯式選項

```vb
# 顯式選項
#
# 向群組成員發送私人訊息。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # PartySay 接收 Text(1) 和 Arg(0); GameActions.SayParty(text, serial) 尋址訊息
    # 由serial發送。順序是先ObjID，再Msg。

    # PartySay 接收 Text(1) 和 Arg(0); GameActions.SayParty(text, serial) 將訊息尋址到發送的 serial。順序是先ObjID，再Msg。
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.PartyPrivateMessageTo(id, "Ready")
    End If
End Sub
```

**參數與執行說明:**

- PartySay 接收 Text(1) 和 Arg(0); GameActions.SayParty(text, serial) 將訊息尋址到發送的 serial。順序是先ObjID，再Msg。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 向群組成員發送私人訊息。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # Bridge 在遊戲串流上發送請求。伺服器規則適用；內建等待
    # 沒有確認。

    # Bridge 在遊戲串流上發送請求。伺服器規則適用；沒有內建的等待確認。
    SendPartyMessage(UO.GetSerial("lasttarget"), "Ready")
End Sub

Sub SendPartyMessage(id, message)
    # ID 必須引用正確的組成員
    If id <> "0x00000000" And Len(message) > 0 Then
        UO.PartyPrivateMessageTo(id, message)
    End If
End Sub
```

**參數與執行說明:**

- Bridge 在遊戲串流上發送請求。伺服器規則適用；沒有內建的等待確認。

---

[ru](API-UO-PartyPrivateMessageTo) · [en](API-UO-PartyPrivateMessageTo-en) · [uk](API-UO-PartyPrivateMessageTo-uk) · [de](API-UO-PartyPrivateMessageTo-de) · [fr](API-UO-PartyPrivateMessageTo-fr) · [it](API-UO-PartyPrivateMessageTo-it) · [es](API-UO-PartyPrivateMessageTo-es) · [zh-tw](API-UO-PartyPrivateMessageTo-zh-tw) · [ja](API-UO-PartyPrivateMessageTo-ja) · [ko](API-UO-PartyPrivateMessageTo-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
