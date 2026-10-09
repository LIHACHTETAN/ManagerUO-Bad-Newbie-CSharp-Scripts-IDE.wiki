# UO.GlobalChatJoinChannel

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Requests entry into the global chat channel.

## Exact syntax

```text
UO.GlobalChatJoinChannel(ChName:Any) -> Unit
```

## Parameters

- `ChName` — Text via ToString; saved as transmitted.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- Sends Send_ChatJoinCommand with the channel name passed in. The presence of a channel and permission to enter is determined by the server. The name of the local active channel is read separately.
- Bridge sends a request on the game stream. Server rules apply; There is no built-in waiting for confirmation.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Requests entry into the global chat channel.

Sends Send_ChatJoinCommand with the channel name passed in. The presence of a channel and permission to enter is determined by the server. The name of the local active channel is read separately.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. GlobalChatJoin

Sends Send_ChatJoinCommand with the channel name passed in. The presence of a channel and permission to enter is determined by the server. The name of the local active channel is read separately.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GlobalChatJoin`.

Bridge sends a request on the game stream. Server rules apply; There is no built-in waiting for confirmation.


## Examples

### Direct call

```vb
# Direct call
#
# Requests entry into the global chat channel.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Requests entry into the global chat channel.

    # Requests entry into the global chat channel.
    UO.GlobalChatJoinChannel("General")
End Sub
```

**Parameter and execution notes:**

- Requests entry into the global chat channel.

### Explicit option

```vb
# Explicit option
#
# Requests entry into the global chat channel.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Sends Send_ChatJoinCommand with the channel name passed in. Channel availability and entry permission
    # defines the server. The name of the local active channel is read separately.

    # Sends Send_ChatJoinCommand with the channel name passed in. The presence of a channel and permission to enter is determined by the server. The name of the local active channel is read separately.
    Dim message = "General"
    If UO.IsOnline() Then
        UO.GlobalChatJoinChannel(message)
    End If
End Sub
```

**Parameter and execution notes:**

- Sends Send_ChatJoinCommand with the channel name passed in. The presence of a channel and permission to enter is determined by the server. The name of the local active channel is read separately.

### Complete helper function

```vb
# Complete helper function
#
# Requests entry into the global chat channel.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Bridge sends a request on the game stream. Server rules apply; built-in wait
    # no confirmation.

    # Bridge sends a request on the game stream. Server rules apply; There is no built-in waiting for confirmation.
    SendText("General")
End Sub

Sub SendText(message)
    # The example skips the empty line here, not API
    If Len(message) > 0 Then
        UO.GlobalChatJoinChannel(message)
    End If
End Sub
```

**Parameter and execution notes:**

- Bridge sends a request on the game stream. Server rules apply; There is no built-in waiting for confirmation.

---

[ru](API-UO-GlobalChatJoinChannel) · [en](API-UO-GlobalChatJoinChannel-en) · [uk](API-UO-GlobalChatJoinChannel-uk) · [de](API-UO-GlobalChatJoinChannel-de) · [fr](API-UO-GlobalChatJoinChannel-fr) · [it](API-UO-GlobalChatJoinChannel-it) · [es](API-UO-GlobalChatJoinChannel-es) · [zh-tw](API-UO-GlobalChatJoinChannel-zh-tw) · [ja](API-UO-GlobalChatJoinChannel-ja) · [ko](API-UO-GlobalChatJoinChannel-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
