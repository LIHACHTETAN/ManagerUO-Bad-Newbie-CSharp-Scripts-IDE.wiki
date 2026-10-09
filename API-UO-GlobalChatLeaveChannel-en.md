# UO.GlobalChatLeaveChannel

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Requests to leave the global chat channel.

## Exact syntax

```text
UO.GlobalChatLeaveChannel() -> Unit
```

## Parameters

No parameters.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- GlobalChatLeave sends Send_ChatLeaveChannelCommand. The local channel name will change after the chat data is processed.
- In the examples, WAIT specifies only a script pause; the end of the pause does not prove that the server has completed the request.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Requests to leave the global chat channel.

GlobalChatLeave sends Send_ChatLeaveChannelCommand. The local channel name will change after the chat data is processed.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. GlobalChatLeave

GlobalChatLeave sends Send_ChatLeaveChannelCommand. The local channel name will change after the chat data is processed.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GlobalChatLeave`.

In the examples, WAIT specifies only a script pause; the end of the pause does not prove that the server has completed the request.


## Examples

### Direct call

```vb
# Direct call
#
# Requests to leave the global chat channel.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Requests to leave the global chat channel.

    # Requests to leave the global chat channel.
    UO.GlobalChatLeaveChannel()
End Sub
```

**Parameter and execution notes:**

- Requests to leave the global chat channel.

### Explicit option

```vb
# Explicit option
#
# Requests to leave the global chat channel.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # GlobalChatLeave sends Send_ChatLeaveChannelCommand. The local channel name will change after
    # processing chat data.

    # GlobalChatLeave sends Send_ChatLeaveChannelCommand. The local channel name will change after the chat data is processed.
    UO.Print(UO.GlobalChatActiveChannel())
    UO.GlobalChatLeaveChannel()
End Sub
```

**Parameter and execution notes:**

- GlobalChatLeave sends Send_ChatLeaveChannelCommand. The local channel name will change after the chat data is processed.

### Complete helper function

```vb
# Complete helper function
#
# Requests to leave the global chat channel.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # In the examples, WAIT specifies only a script pause; the end of the pause does not prove the request has been completed
    # server.

    # In the examples, WAIT specifies only a script pause; the end of the pause does not prove that the server has completed the request.
    UO.GlobalChatLeaveChannel()
    UO.Wait(500)
    UO.Print(UO.GlobalChatActiveChannel())
End Sub
```

**Parameter and execution notes:**

- In the examples, WAIT specifies only a script pause; the end of the pause does not prove that the server has completed the request.

---

[ru](API-UO-GlobalChatLeaveChannel) · [en](API-UO-GlobalChatLeaveChannel-en) · [uk](API-UO-GlobalChatLeaveChannel-uk) · [de](API-UO-GlobalChatLeaveChannel-de) · [fr](API-UO-GlobalChatLeaveChannel-fr) · [it](API-UO-GlobalChatLeaveChannel-it) · [es](API-UO-GlobalChatLeaveChannel-es) · [zh-tw](API-UO-GlobalChatLeaveChannel-zh-tw) · [ja](API-UO-GlobalChatLeaveChannel-ja) · [ko](API-UO-GlobalChatLeaveChannel-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
