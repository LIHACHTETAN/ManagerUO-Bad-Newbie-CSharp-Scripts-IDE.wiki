# UO.PartySay

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

向整個群組發送訊息。

## 完整語法

```text
UO.PartySay(Msg:Any) -> Unit
```

## 參數

- `Msg` — 透過 ToString 發送簡訊；儲存為已發送。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- 呼叫 GameActions.SayParty(text, 0)。零serial表示群組訊息；群組的組成和傳遞由伺服器決定。
- Bridge 在遊戲串流上發送請求。伺服器規則適用；沒有內建的等待確認。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

向整個群組發送訊息。

呼叫 GameActions.SayParty(text, 0)。零serial表示群組訊息；群組的組成和傳遞由伺服器決定。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. PartySay

呼叫 GameActions.SayParty(text, 0)。零serial表示群組訊息；群組的組成和傳遞由伺服器決定。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `PartySay`.

Bridge 在遊戲串流上發送請求。伺服器規則適用；沒有內建的等待確認。


## 範例

### 直接來電

```vb
# 直接來電
#
# 向整個群組發送訊息。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 向整個群組發送訊息。

    # 向整個群組發送訊息。
    UO.PartySay("Ready")
End Sub
```

**參數與執行說明:**

- 向整個群組發送訊息。

### 顯式選項

```vb
# 顯式選項
#
# 向整個群組發送訊息。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 呼叫 GameActions.SayParty(text, 0)。零serial表示群組訊息；組成
    # 群組和傳遞由伺服器決定。

    # 呼叫 GameActions.SayParty(text, 0)。零serial表示群組訊息；群組的組成和傳遞由伺服器決定。
    Dim message = "Ready"
    If UO.IsOnline() Then
        UO.PartySay(message)
    End If
End Sub
```

**參數與執行說明:**

- 呼叫 GameActions.SayParty(text, 0)。零serial表示群組訊息；群組的組成和傳遞由伺服器決定。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 向整個群組發送訊息。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # Bridge 在遊戲串流上發送請求。伺服器規則適用；內建等待
    # 沒有確認。

    # Bridge 在遊戲串流上發送請求。伺服器規則適用；沒有內建的等待確認。
    SendText("Ready")
End Sub

Sub SendText(message)
    # 此範例跳過此處的空白行，而不是 API
    If Len(message) > 0 Then
        UO.PartySay(message)
    End If
End Sub
```

**參數與執行說明:**

- Bridge 在遊戲串流上發送請求。伺服器規則適用；沒有內建的等待確認。

---

[ru](API-UO-PartySay) · [en](API-UO-PartySay-en) · [uk](API-UO-PartySay-uk) · [de](API-UO-PartySay-de) · [fr](API-UO-PartySay-fr) · [it](API-UO-PartySay-it) · [es](API-UO-PartySay-es) · [zh-tw](API-UO-PartySay-zh-tw) · [ja](API-UO-PartySay-ja) · [ko](API-UO-PartySay-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
