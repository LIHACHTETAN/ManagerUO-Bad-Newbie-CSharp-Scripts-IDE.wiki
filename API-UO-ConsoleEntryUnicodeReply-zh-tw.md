# UO.ConsoleEntryUnicodeReply

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

透過 MessageManager.SendServerPromptResponse 向活動伺服器 prompt 回覆文字。

## 完整語法

```text
UO.ConsoleEntryUnicodeReply(Text:Any) -> Unit
```

## 參數

- `Text` — 要轉換為字串的值。空字串作為空響應發送。

## 傳回值

Unit - 沒有回傳值。

## 行為

- 兩隊都被送到ReplyServerPrompt。根據已儲存的狀態server prompt選擇封裝類型ASCII/Unicode；指令名稱不強制進行單獨的編碼。如果沒有活動的 prompt，則管理器不會傳送回應。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteClientApiCompatibility

透過 MessageManager.SendServerPromptResponse 向活動伺服器 prompt 回覆文字。此階段稱為`ReplyServerPrompt`。兩隊前往ReplyServerPrompt。根據已儲存的狀態server prompt選擇封裝類型ASCII/Unicode；指令名稱不強制使用單獨的編碼。如果沒有活動的 prompt，則管理器不會傳送回應。

```csharp
case "consoleentryunicodereply": bridge.ReplyServerPrompt(Text(0)); return InjectionValue.Unit;
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. ReplyServerPrompt

`ReplyServerPrompt` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public void ReplyServerPrompt(string text) => Invoke(() => _world.MessageManager.SendServerPromptResponse(text ?? string.Empty));
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `ReplyServerPrompt`.

#### 3. SendServerPromptResponse

`SendServerPromptResponse` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public void SendServerPromptResponse(string text)
        {
            if (PromptData.Prompt == ConsolePrompt.ASCII)
            {
                NetClient.Socket.Send_ASCIIPromptResponse(_world, text, text.Length < 1);
            }
            else if (PromptData.Prompt == ConsolePrompt.Unicode)
            {
                NetClient.Socket.Send_UnicodePromptResponse(_world, text, Settings.GlobalSettings.Language, text.Length < 1);
            }

            PromptData = default;
        }
```

專案來源: `src/ClassicUO.Client/Game/Managers/MessageManager.cs`; 功能 `SendServerPromptResponse`.

外部指令的結果：Unit - 無回傳值。


## 範例

### 回覆 prompt

```vb
# 回覆 prompt
#
# 透過 MessageManager.SendServerPromptResponse 向活動伺服器 prompt 回覆文字。
#
# Unit - 沒有回傳值。

SUB Main()
    # 發送是指當前伺服器輸入的請求。

    # 發送是指當前伺服器輸入的請求。
    UO.ConsoleEntryUnicodeReply('reply')
END SUB
```

**參數與執行說明:**

- 發送是指當前伺服器輸入的請求。

### 空答案

```vb
# 空答案
#
# 透過 MessageManager.SendServerPromptResponse 向活動伺服器 prompt 回覆文字。
#
# Unit - 沒有回傳值。

SUB Main()
    # 空文本將作為空響應發送給經理。

    # 空文本將作為空響應發送給經理。
    UO.ConsoleEntryUnicodeReply('')
END SUB
```

**參數與執行說明:**

- 空文本將作為空響應發送給經理。

### 變數的反應

```vb
# 變數的反應
#
# 透過 MessageManager.SendServerPromptResponse 向活動伺服器 prompt 回覆文字。
#
# Unit - 沒有回傳值。

SUB Main()
    # 變數名稱不影響所選格式 server prompt。

    # 變數名稱不影響所選格式 server prompt。
    VAR reply = 'New item name'
    UO.ConsoleEntryUnicodeReply(reply)
END SUB
```

**參數與執行說明:**

- 變數名稱不影響所選格式 server prompt。

---

[ru](API-UO-ConsoleEntryUnicodeReply) · [en](API-UO-ConsoleEntryUnicodeReply-en) · [uk](API-UO-ConsoleEntryUnicodeReply-uk) · [de](API-UO-ConsoleEntryUnicodeReply-de) · [fr](API-UO-ConsoleEntryUnicodeReply-fr) · [it](API-UO-ConsoleEntryUnicodeReply-it) · [es](API-UO-ConsoleEntryUnicodeReply-es) · [zh-tw](API-UO-ConsoleEntryUnicodeReply-zh-tw) · [ja](API-UO-ConsoleEntryUnicodeReply-ja) · [ko](API-UO-ConsoleEntryUnicodeReply-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
