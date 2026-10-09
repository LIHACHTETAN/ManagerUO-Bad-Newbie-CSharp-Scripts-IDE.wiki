# UO.GlobalChatActiveChannel

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads ChatManager.CurrentChannelName.

## Exact syntax

```text
UO.GlobalChatActiveChannel() -> Any
```

## Parameters

No parameters.

## Returns

String - CurrentChannelName or an empty line if the channel is not selected.

## Behavior

- Reads ChatManager.CurrentChannelName. Empty line - no name, no error code; the channel itself is not entered.
- Reads the current local state. There is no package, target and automatic update; individual reads may see different states.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Reads ChatManager.CurrentChannelName.

Reads ChatManager.CurrentChannelName. Empty line - no name, no error code; the channel itself is not entered.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. GlobalChatActiveChannel

Reads ChatManager.CurrentChannelName. Empty line - no name, no error code; the channel itself is not entered.

String - CurrentChannelName or an empty line if the channel is not selected.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GlobalChatActiveChannel`.

Reads the current local state. There is no package, target and automatic update; individual reads may see different states.


## Examples

### Direct call

```vb
# Direct call
#
# Reads ChatManager.CurrentChannelName.
#
# String - CurrentChannelName or an empty line if the channel is not selected.

Sub Main()
    # Reads ChatManager.CurrentChannelName.

    # Reads ChatManager.CurrentChannelName.
    UO.Print(UO.GlobalChatActiveChannel())
End Sub
```

**Parameter and execution notes:**

- Reads ChatManager.CurrentChannelName.

### Explicit option

```vb
# Explicit option
#
# Reads ChatManager.CurrentChannelName.
#
# String - CurrentChannelName or an empty line if the channel is not selected.

Sub Main()
    # Reads ChatManager.CurrentChannelName. Empty line - no name, no error code; entrance to
    # the channel itself is not executed.

    # Reads ChatManager.CurrentChannelName. Empty line - no name, no error code; the channel itself is not entered.
    Dim channel = UO.GlobalChatActiveChannel()
    If Len(channel) > 0 Then
        UO.Print(channel)
    End If
End Sub
```

**Parameter and execution notes:**

- Reads ChatManager.CurrentChannelName. Empty line - no name, no error code; the channel itself is not entered.

### Complete helper function

```vb
# Complete helper function
#
# Reads ChatManager.CurrentChannelName.
#
# String - CurrentChannelName or an empty line if the channel is not selected.

Sub Main()
    # Reads the current local state. There is no package, target and automatic update; separate
    # readings can see different states.

    # Reads the current local state. There is no package, target and automatic update; individual reads may see different states.
    Dim before = UO.GlobalChatActiveChannel()
    UO.Wait(500)
    Dim after = UO.GlobalChatActiveChannel()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**Parameter and execution notes:**

- Reads the current local state. There is no package, target and automatic update; individual reads may see different states.

---

[ru](API-UO-GlobalChatActiveChannel) · [en](API-UO-GlobalChatActiveChannel-en) · [uk](API-UO-GlobalChatActiveChannel-uk) · [de](API-UO-GlobalChatActiveChannel-de) · [fr](API-UO-GlobalChatActiveChannel-fr) · [it](API-UO-GlobalChatActiveChannel-it) · [es](API-UO-GlobalChatActiveChannel-es) · [zh-tw](API-UO-GlobalChatActiveChannel-zh-tw) · [ja](API-UO-GlobalChatActiveChannel-ja) · [ko](API-UO-GlobalChatActiveChannel-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
