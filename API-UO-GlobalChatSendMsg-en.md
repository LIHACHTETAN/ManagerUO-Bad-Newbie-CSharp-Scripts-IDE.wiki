# UO.GlobalChatSendMsg

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Sends a message to the global chat.

## Exact syntax

```text
UO.GlobalChatSendMsg(MsgText:Any) -> Unit
```

## Parameters

- `MsgText` — Text via ToString; saved as transmitted.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- Sends Send_ChatMessageCommand with the transmitted text. The channel uses the client/server chat state; the team does not choose the channel itself.
- Bridge sends a request on the game stream. Server rules apply; There is no built-in waiting for confirmation.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Sends a message to the global chat.

Sends Send_ChatMessageCommand with the transmitted text. The channel uses the client/server chat state; the team does not choose the channel itself.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. GlobalChatSend

Sends Send_ChatMessageCommand with the transmitted text. The channel uses the client/server chat state; the team does not choose the channel itself.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GlobalChatSend`.

Bridge sends a request on the game stream. Server rules apply; There is no built-in waiting for confirmation.


## Examples

### Direct call

```vb
# Direct call
#
# Sends a message to the global chat.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Sends a message to the global chat.

    # Sends a message to the global chat.
    UO.GlobalChatSendMsg("Hello")
End Sub
```

**Parameter and execution notes:**

- Sends a message to the global chat.

### Explicit option

```vb
# Explicit option
#
# Sends a message to the global chat.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Sends Send_ChatMessageCommand with the transmitted text. The channel uses the chat state
    # client/server; the team does not choose the channel itself.

    # Sends Send_ChatMessageCommand with the transmitted text. The channel uses the client/server chat state; the team does not choose the channel itself.
    Dim message = "Hello"
    If UO.IsOnline() Then
        UO.GlobalChatSendMsg(message)
    End If
End Sub
```

**Parameter and execution notes:**

- Sends Send_ChatMessageCommand with the transmitted text. The channel uses the client/server chat state; the team does not choose the channel itself.

### Complete helper function

```vb
# Complete helper function
#
# Sends a message to the global chat.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Bridge sends a request on the game stream. Server rules apply; built-in wait
    # no confirmation.

    # Bridge sends a request on the game stream. Server rules apply; There is no built-in waiting for confirmation.
    SendText("Hello")
End Sub

Sub SendText(message)
    # The example skips the empty line here, not API
    If Len(message) > 0 Then
        UO.GlobalChatSendMsg(message)
    End If
End Sub
```

**Parameter and execution notes:**

- Bridge sends a request on the game stream. Server rules apply; There is no built-in waiting for confirmation.

---

[ru](API-UO-GlobalChatSendMsg) · [en](API-UO-GlobalChatSendMsg-en) · [uk](API-UO-GlobalChatSendMsg-uk) · [de](API-UO-GlobalChatSendMsg-de) · [fr](API-UO-GlobalChatSendMsg-fr) · [it](API-UO-GlobalChatSendMsg-it) · [es](API-UO-GlobalChatSendMsg-es) · [zh-tw](API-UO-GlobalChatSendMsg-zh-tw) · [ja](API-UO-GlobalChatSendMsg-ja) · [ko](API-UO-GlobalChatSendMsg-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
