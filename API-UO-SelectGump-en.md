# UO.SelectGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Selects an existing server gump for subsequent calls.

## Exact syntax

```text
UO.SelectGump(id:Any) -> Unit
```

## Parameters

- `id` — Integer: Matches LocalSerial or ServerSerial first, then the zero index in the current list gumps. These are not ID buttons.
- `gumpId` — Integer: Matches LocalSerial or ServerSerial first, then the zero index in the current list gumps. These are not ID buttons.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- Bridge.SelectGump saves _selectedServerGump. If serial does not match, takes the index 0..count-1. Not found - the selected gump becomes null and a message is displayed.
- Gump does not open and no response is sent to the server. Indexes change when windows are opened/closed; for stable selection use the current serial/id.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. SelectGump

Selects an existing server gump for subsequent calls.

Bridge.SelectGump saves _selectedServerGump. If serial does not match, takes the index 0..count-1. Not found - the selected gump becomes null and a message is displayed.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `SelectGump`.

#### 2. SelectGump

Bridge.SelectGump saves _selectedServerGump. If serial does not match, takes the index 0..count-1. Not found - the selected gump becomes null and a message is displayed.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `SelectGump`.

Gump does not open and no response is sent to the server. Indexes change when windows are opened/closed; for stable selection use the current serial/id.


## Examples

### Direct call

```vb
# Direct call
#
# Selects an existing server gump for subsequent calls.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Selects an existing server gump for subsequent calls.

    # Selects an existing server gump for subsequent calls.
    If UO.GumpExists(0) Then
        UO.SelectGump(0)
    End If
End Sub
```

**Parameter and execution notes:**

- Selects an existing server gump for subsequent calls.

### Explicit option

```vb
# Explicit option
#
# Selects an existing server gump for subsequent calls.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Bridge.SelectGump saves _selectedServerGump. If serial does not match, takes the index
    # 0..count-1. Not found - the selected gump becomes null and a message is displayed.

    # Bridge.SelectGump saves _selectedServerGump. If serial does not match, takes the index 0..count-1. Not found - the selected gump becomes null and a message is displayed.
    If UO.GetGumpsCount() > 0 Then
        Dim serial = UO.GetGumpSerial(0)
        UO.SelectGump(serial)
    End If
End Sub
```

**Parameter and execution notes:**

- Bridge.SelectGump saves _selectedServerGump. If serial does not match, takes the index 0..count-1. Not found - the selected gump becomes null and a message is displayed.

### Complete helper function

```vb
# Complete helper function
#
# Selects an existing server gump for subsequent calls.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Gump does not open and no response is sent to the server. Indices change when opening/closing
    # windows; for stable selection use the current serial/id.

    # Gump does not open and no response is sent to the server. Indexes change when windows are opened/closed; for stable selection use the current serial/id.
    If UO.GetGumpsCount() > 0 Then
        UO.SelectGump(0)
        UO.Print(UO.LastGump("gumpid"))
    End If
End Sub
```

**Parameter and execution notes:**

- Gump does not open and no response is sent to the server. Indexes change when windows are opened/closed; for stable selection use the current serial/id.

---

[ru](API-UO-SelectGump) · [en](API-UO-SelectGump-en) · [uk](API-UO-SelectGump-uk) · [de](API-UO-SelectGump-de) · [fr](API-UO-SelectGump-fr) · [it](API-UO-SelectGump-it) · [es](API-UO-SelectGump-es) · [zh-tw](API-UO-SelectGump-zh-tw) · [ja](API-UO-SelectGump-ja) · [ko](API-UO-SelectGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
