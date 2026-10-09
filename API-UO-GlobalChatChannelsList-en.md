# UO.GlobalChatChannelsList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Bridge returns ChatManager.Channels.Keys.OrderBy(name => name).

## Exact syntax

```text
UO.GlobalChatChannelsList() -> Any
```

## Parameters

No parameters.

## Returns

Array rows of channel names, sorted by name. An empty local table produces an empty array.

## Behavior

- Bridge returns ChatManager.Channels.Keys.OrderBy(name => name). The list is known to the client and may not be complete until the server updates.
- Reads the current local state. There is no package, target and automatic update; individual reads may see different states.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Bridge returns ChatManager.Channels.Keys.OrderBy(name => name).

Bridge returns ChatManager.Channels.Keys.OrderBy(name => name). The list is known to the client and may not be complete until the server updates.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. GlobalChatChannels

Bridge returns ChatManager.Channels.Keys.OrderBy(name => name). The list is known to the client and may not be complete until the server updates.

Array rows of channel names, sorted by name. An empty local table produces an empty array.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GlobalChatChannels`.

Reads the current local state. There is no package, target and automatic update; individual reads may see different states.


## Examples

### Direct call

```vb
# Direct call
#
# Bridge returns ChatManager.Channels.Keys.OrderBy(name => name).
#
# Array rows of channel names, sorted by name. An empty local table produces an empty
# array.

Sub Main()
    # Bridge returns ChatManager.Channels.Keys.OrderBy(name => name).

    # Bridge returns ChatManager.Channels.Keys.OrderBy(name => name).
    Dim channels = UO.GlobalChatChannelsList()
    UO.Print(UO.GetArrayLength(channels))
End Sub
```

**Parameter and execution notes:**

- Bridge returns ChatManager.Channels.Keys.OrderBy(name => name).

### Explicit option

```vb
# Explicit option
#
# Bridge returns ChatManager.Channels.Keys.OrderBy(name => name).
#
# Array rows of channel names, sorted by name. An empty local table produces an empty
# array.

Sub Main()
    # Bridge returns ChatManager.Channels.Keys.OrderBy(name => name). The list is known to the client and
    # may not be complete until server update.

    # Bridge returns ChatManager.Channels.Keys.OrderBy(name => name). The list is known to the client and may not be complete until the server updates.
    Dim channels = UO.GlobalChatChannelsList()
    If UO.GetArrayLength(channels) > 0 Then
        UO.Print(channels[0])
    End If
End Sub
```

**Parameter and execution notes:**

- Bridge returns ChatManager.Channels.Keys.OrderBy(name => name). The list is known to the client and may not be complete until the server updates.

### Complete helper function

```vb
# Complete helper function
#
# Bridge returns ChatManager.Channels.Keys.OrderBy(name => name).
#
# Array rows of channel names, sorted by name. An empty local table produces an empty
# array.

Sub Main()
    # Reads the current local state. There is no package, target and automatic update; separate
    # readings can see different states.

    # Reads the current local state. There is no package, target and automatic update; individual reads may see different states.
    Dim before = UO.GlobalChatChannelsList()
    UO.Wait(500)
    Dim after = UO.GlobalChatChannelsList()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**Parameter and execution notes:**

- Reads the current local state. There is no package, target and automatic update; individual reads may see different states.

---

[ru](API-UO-GlobalChatChannelsList) · [en](API-UO-GlobalChatChannelsList-en) · [uk](API-UO-GlobalChatChannelsList-uk) · [de](API-UO-GlobalChatChannelsList-de) · [fr](API-UO-GlobalChatChannelsList-fr) · [it](API-UO-GlobalChatChannelsList-it) · [es](API-UO-GlobalChatChannelsList-es) · [zh-tw](API-UO-GlobalChatChannelsList-zh-tw) · [ja](API-UO-GlobalChatChannelsList-ja) · [ko](API-UO-GlobalChatChannelsList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
