# UO.SetGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Changes the field of an existing server gump.

## Exact syntax

```text
UO.SetGump(gumpId:Any, identifier:Any, key:Any, stateValue:Any) -> Unit
UO.SetGump(identifier:Any, key:Any, stateValue:Any) -> Unit
```

## Parameters

- `gumpId` — Four argument form only: serial/id or zero index gump. Form with three uses -1 - selected/last gump.
- `identifier` — String "checkbox", "radio" or "textentry", case is not important. An unsupported name does not change the field.
- `key` — Integer: first LocalSerial/ID element, then zero index among elements of the specified type. No element - error message.
- `stateValue` — For checkbox/radio: "checked", "true" case insensitive or non-zero recognized Integer includes; the other turns off. For textentry - all text via ToString.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- SetGumpValue calls TrySetGumpValue; when 0 displays a message. Changes the local field of an already existing gump and does not register hook waiting for a new window.
- Changing checkbox/textentry does not send a response to the server by itself. To answer, select the button via SendGumpSelect/WaitGump; Radio buttons are processed in a separate view.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. SetGump

Changes the field of an existing server gump.

SetGumpValue calls TrySetGumpValue; when 0 displays a message. Changes the local field of an already existing gump and does not register hook waiting for a new window.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `SetGump`.

#### 2. SetGumpValue

SetGumpValue calls TrySetGumpValue; when 0 displays a message. Changes the local field of an already existing gump and does not register hook waiting for a new window.

Changing checkbox/textentry does not send a response to the server by itself. To answer, select the button via SendGumpSelect/WaitGump; Radio buttons are processed in a separate view.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `SetGumpValue`.

#### 3. TrySetGumpValueUnsafe

Changing checkbox/textentry does not send a response to the server by itself. To answer, select the button via SendGumpSelect/WaitGump; Radio buttons are processed in a separate view.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `TrySetGumpValueUnsafe`.

Changing checkbox/textentry does not send a response to the server by itself. To answer, select the button via SendGumpSelect/WaitGump; Radio buttons are processed in a separate view.


## Examples

### Direct call

```vb
# Direct call
#
# Changes the field of an existing server gump.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Changes the field of an existing server gump.

    # Changes the field of an existing server gump.
    If UO.GetGumpsCount() > 0 Then
        UO.SetGump("checkbox", 0, 1)
    End If
End Sub
```

**Parameter and execution notes:**

- Changes the field of an existing server gump.

### Explicit option

```vb
# Explicit option
#
# Changes the field of an existing server gump.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # SetGumpValue calls TrySetGumpValue; when 0 displays a message. Changes the local field already
    # existing gump and does not register hook waiting for a new window.

    # SetGumpValue calls TrySetGumpValue; when 0 displays a message. Changes the local field of an already existing gump and does not register hook waiting for a new window.
    If UO.GetGumpsCount() > 0 Then
        UO.SetGump(0, "textentry", 0, "Example")
    End If
End Sub
```

**Parameter and execution notes:**

- SetGumpValue calls TrySetGumpValue; when 0 displays a message. Changes the local field of an already existing gump and does not register hook waiting for a new window.

### Complete helper function

```vb
# Complete helper function
#
# Changes the field of an existing server gump.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Changing checkbox/textentry does not send a response to the server by itself. To answer, select
    # button via SendGumpSelect/WaitGump; radio buttons are processed in a separate view.

    # Changing checkbox/textentry does not send a response to the server by itself. To answer, select the button via SendGumpSelect/WaitGump; Radio buttons are processed in a separate view.
    If UO.GetGumpsCount() > 0 Then
        UO.SetGump("radio", 0, "true")
        UO.SetGump("checkbox", 0, 0)
    End If
End Sub
```

**Parameter and execution notes:**

- Changing checkbox/textentry does not send a response to the server by itself. To answer, select the button via SendGumpSelect/WaitGump; Radio buttons are processed in a separate view.

---

[ru](API-UO-SetGump) · [en](API-UO-SetGump-en) · [uk](API-UO-SetGump-uk) · [de](API-UO-SetGump-de) · [fr](API-UO-SetGump-fr) · [it](API-UO-SetGump-it) · [es](API-UO-SetGump-es) · [zh-tw](API-UO-SetGump-zh-tw) · [ja](API-UO-SetGump-ja) · [ko](API-UO-SetGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
